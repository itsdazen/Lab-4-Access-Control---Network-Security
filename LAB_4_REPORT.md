# Lab Report: Lab 4 — Access Control & Network Security
**Course:** IKB42603 Cloud Computing Security Essentials  
**Instructor:** Nor Adani Kamal Mohammad Nasir   
**Student Name:** Muhammad Danish  
**Institution:** UniKL MIIT  
**Focus:** AuthN vs AuthZ, MFA, RBAC, Network Segmentation, Firewall Rules, and Container Hardening (Docker & Kubernetes)  

---

## Summary

In modern cloud computing environments, identity serves as the fundamental security perimeter. As infrastructure transitions to shared public clouds, containerized microservices, and orchestrated clusters (such as Kubernetes), traditional perimeter-only security models (castle-and-moat) are insufficient. Security must be enforced at every layer through **Defense-in-Depth** and the **Principle of Least Privilege (PoLP)**.

This laboratory session focuses on two critical domain pillars of cloud security:
1. **Access Control (Session A - Week 7):**
   - **Authentication (AuthN):** Verifying the identity of users and services requesting access (implementing HTTP Basic Authentication and Multi-Factor Authentication with Time-Based One-Time Passwords).
   - **Authorization (AuthZ):** Restricting authenticated entities to specific, explicitly granted actions using Role-Based Access Control (RBAC) within Kubernetes clusters.
2. **Network Security & Host Hardening (Session B - Week 8):**
   - **Network Segmentation:** Isolating microservices into distinct virtual networks (Frontend vs. Backend) to block unauthorized lateral movement.
   - **Firewall Rules (Default-Deny):** Enforcing explicit whitelist policies on host traffic, mirroring cloud Security Groups.
   - **Container & Host Hardening:** Minimizing attack surface by configuring containers with non-root user accounts, read-only root filesystems, dropped Linux capabilities, and scanning base images for known vulnerabilities (CVEs) using Trivy.

---

## Technical Prerequisites

The laboratory environment was executed on a system equipped with:
- **Docker Engine & CLI:** Container runtime and image management.
- **Kind (Kubernetes in Docker):** Local Kubernetes cluster creation tool (`ccse-lab4`).
- **kubectl:** Kubernetes command-line interface for RBAC management.
- **oathtool:** Command-line tool for generating and validating TOTP multi-factor authentication codes.
- **Trivy (by Aqua Security):** Vulnerability scanner for container images.
- **Netcat (`nc`), Curl, and `iptables`:** Utilities for testing connectivity and configuring Linux firewall rules.

---

## Session A: Access Control (Authentication & Authorization)

### Task 1 — Authentication: A Password-Protected Service

#### Objective & Implementation
Authentication verifies identity ("Who are you?"). In this task, an Nginx web server was deployed behind HTTP Basic Authentication requiring a valid user credential (`student:P@ssw0rd!`).

1. A hashed password entry was created using an Alpine-based Apache `htpasswd` container:
   ```bash
   docker run --rm httpd:alpine htpasswd -nbB student 'P@ssw0rd!' > htpasswd.txt
   ```
2. An Nginx configuration (`default.conf`) was defined with `auth_basic` enabled:
   ```nginx
   server { 
       listen 80;
       location / { 
           auth_basic "Restricted";
           auth_basic_user_file /etc/nginx/.htpasswd;
           return 200 'Authenticated OK\n'; 
       } 
   }
   ```
3. Nginx container `authsvc` was deployed on port 8080 with mounted configuration and password files:
   ```bash
   docker run --rm -d --name authsvc -p 8080:80 \
     -v $(pwd)/default.conf:/etc/nginx/conf.d/default.conf \
     -v $(pwd)/htpasswd.txt:/etc/nginx/.htpasswd nginx
   ```
4. Verification was conducted using `curl`:
   - Unauthenticated request:
     ```bash
     curl -s -o /dev/null -w 'no-creds: %{http_code}\n' http://localhost:8080
     ```
     *Output:* `401 Unauthorized`
   - Authenticated request:
     ```bash
     curl -s -u student:'P@ssw0rd!' http://localhost:8080
     ```
     *Output:* `Authenticated OK` (HTTP `200`)

#### Task 1. Evidence
![Task 1 - Password-Protected Service](Evidence/Task%201.png)

---

### Task 2 — Add a Second Factor (MFA / TOTP)

#### Objective & Implementation
Passwords alone are vulnerable to dictionary attacks, keylogging, and credential stuffing. Multi-Factor Authentication (MFA) introduces a second factor (something you *have*) alongside static credentials (something you *know*).

1. A 20-character base32 secret was generated using entropy from `/dev/urandom`:
   ```bash
   SECRET=$(head -c20 /dev/urandom | base32)
   echo "Enrol this secret in an authenticator app: $SECRET"
   ```
2. A 6-digit Time-based One-Time Password (TOTP) code was generated:
   ```bash
   oathtool --totp -b "$SECRET"
   ```
3. Code validation logic was executed to compare user input against the expected value:
   ```bash
   read -p 'Enter the 6-digit code: ' CODE
   [ "$CODE" = "$(oathtool --totp -b "$SECRET")" ] && echo 'MFA OK' || echo 'MFA FAILED'
   ```

#### Task 2. Evidence 
![Task 2 - MFA / TOTP Execution](Evidence/Task%202.png)

---

### Task 3 — Authorization: RBAC Roles

#### Objective & Implementation
Authorization decides permissions ("What are you allowed to do?"). In Kubernetes, Role-Based Access Control (RBAC) regulates user and service account actions based on roles assigned within namespaces.

1. A local Kubernetes cluster named `ccse-lab4` was provisioned using Kind:
   ```bash
   kind create cluster --name ccse-lab4
   ```
2. Namespace `app` and ServiceAccount `dev` were created:
   ```bash
   kubectl create namespace app
   kubectl create serviceaccount dev -n app
   ```
3. A restricted Role (`dev-role`) was defined allowing only `get` and `list` operations on `pods`:
   ```bash
   kubectl create role dev-role -n app --verb=get,list --resource=pods
   ```
4. The role was bound to the `dev` service account via a RoleBinding (`dev-rb`):
   ```bash
   kubectl create rolebinding dev-rb -n app --role=dev-role --serviceaccount=app:dev
   ```
5. Permission evaluation was conducted using `kubectl auth can-i`:
   ```bash
   SA=system:serviceaccount:app:dev
   kubectl auth can-i list pods -n app --as=$SA       # Output: yes
   kubectl auth can-i create deploy -n app --as=$SA   # Output: no
   kubectl auth can-i delete pods -n app --as=$SA     # Output: no
   ```

#### Task 3. Evidence 
![Task 3.1 - Kubernetes RBAC Creation](Evidence/Task%203.1.png)

![Task 3.2 - Kubernetes Auth Can-I Checks](Evidence/Task%203.2.png)

---

## Session B: Network Security & Host Hardening

### Task 4 — Network Segmentation (Three-Tier)

#### Objective & Implementation
Network segmentation restricts traffic between application tiers to contain lateral movement in the event of a container compromise (Defense-in-Depth).

1. Isolated Docker networks `frontend-net` and `backend-net` were created:
   ```bash
   docker network create frontend-net
   docker network create backend-net
   ```
2. Three tier containers were launched:
   - `db` (Redis) attached strictly to `backend-net`:
     ```bash
     docker run -d --name db --network backend-net redis:alpine
     ```
   - `app` (Nginx backend) connected to both `backend-net` and `frontend-net`:
     ```bash
     docker run -d --name app --network backend-net nginx
     docker network connect frontend-net app
     ```
   - `web` (Nginx frontend) attached strictly to `frontend-net`:
     ```bash
     docker run -d --name web --network frontend-net nginx
     ```
3. Verification of network isolation:
   - **Frontend to DB Direct Access (Should FAIL):**
     ```bash
     docker exec web sh -c 'apk add -q curl; curl -s -m 3 db:6379 || echo BLOCKED'
     ```
     *Result:* `BLOCKED`
   - **Backend App to DB Access (Should WORK):**
     ```bash
     docker exec app sh -c 'apk add -q curl; nc -z -w3 db 6379 && echo REACHABLE'
     ```
     *Result:* `REACHABLE`

#### Task 4. Evidence 
![Task 4.1 - Network Setup](Evidence/Task%204.1.png)

![Task 4.2 - Segmentation Verification](Evidence/Task%204.2.png)

---

### Task 5 — Firewall Rules (Default-Deny)

#### Objective & Implementation
A **Default-Deny** firewall posture drops all incoming traffic unless explicitly permitted, mirroring cloud Security Group behavior.

1. Inside a container with network administration capabilities (`NET_ADMIN`), `iptables` rules were applied:
   ```bash
   docker run --rm --cap-add=NET_ADMIN alpine sh -c '\
    apk add -q iptables; \
    iptables -P INPUT DROP; \
    iptables -A INPUT -p tcp --dport 443 -j ACCEPT; \
    iptables -A INPUT -i lo -j ACCEPT; \
    iptables -L INPUT -n'
   ```
2. **Rule Analysis:**
   - `iptables -P INPUT DROP`: Default policy sets all unhandled incoming packets to be silently dropped.
   - `iptables -A INPUT -p tcp --dport 443 -j ACCEPT`: Explicitly permits HTTPS traffic on port 443.
   - `iptables -A INPUT -i lo -j ACCEPT`: Permits internal loopback interface communication.

#### Task 5. Evidence 
![Task 5 - Firewall Rules](Evidence/Task%205.png)

---

### Task 6 — Container / Host Hardening & Vulnerability Scanning

#### Objective & Implementation
Hardening reduces the container attack surface by enforcing strict containment parameters and scanning base images for known vulnerabilities.

1. **Hardened Container Deployment:**
   ```bash
   docker run -d --name hardened \
    --user 1000:1000 \
    --read-only \
    --cap-drop=ALL \
    --security-opt no-new-privileges \
    --tmpfs /tmp \
    nginxinc/nginx-unprivileged
   ```
2. **Hardening Attributes:**
   - `--user 1000:1000`: Runs container process under unprivileged UID/GID 1000 instead of root.
   - `--read-only`: Mounts the root filesystem as read-only, preventing binary tampering or script injection.
   - `--cap-drop=ALL`: Drops all kernel capabilities (e.g., `CAP_NET_RAW`, `CAP_SYS_ADMIN`).
   - `--security-opt no-new-privileges`: Disables child processes from gaining elevated privileges via setuid binaries.
   - `--tmpfs /tmp`: Provides an isolated in-memory temporary directory for non-persistent writes.

3. **Container Inspection Verification:**
   ```bash
   docker inspect hardened --format 'User={{.Config.User}} ReadOnly={{.HostConfig.ReadonlyRootfs}}'
   ```
   *Output:* `User=1000:1000 ReadOnly=true`

4. **Image Vulnerability Scanning with Trivy:**
   ```bash
   docker run --rm aquasec/trivy image --severity HIGH,CRITICAL nginx:alpine | head -20
   ```
   *Output:* Scanned `nginx:alpine` and reported identified high/critical vulnerabilities.

#### Task 6. Evidence 
![Task 6.1 - Hardened Container Startup](Evidence/Task%206.1.png)

![Task 6.2 - Trivy Scanning Process](Evidence/Task%206.2%20Run%20%26%26%20Porecess.png)

![Task 6.3 - Trivy Scan Output](Evidence/Task%206.3%20Ouput%20for%206.2.png)

---

## Verification Commands & Output

As required by the lab manual, the exact state of the Kubernetes RoleBinding and Docker container capability dropping was verified using the following commands:

```bash
# Verify Kubernetes RoleBinding configuration
kubectl get rolebinding dev-rb -n app -o yaml

# Verify Docker container dropped capabilities
docker inspect hardened --format '{{json .HostConfig.CapDrop}}'
```

**Output Verification Summary:**
- `RoleBinding dev-rb`: Correctly references `Role/dev-role` and binds to `ServiceAccount/dev` in namespace `app`.
- `CapDrop`: Confirmed output `["ALL"]`.

![Verification Commands Evidence](Evidence/Verification%20Command.png)

---

## Cleanup & Teardown

To restore the environment and release host resources, all created containers, virtual networks, and the local Kind cluster were deleted:

```bash
docker rm -f authsvc db app web hardened 2>/dev/null
docker network rm frontend-net backend-net 2>/dev/null
kind delete cluster --name ccse-lab4
```

![Cleanup & Teardown Evidence](Evidence/Cleanup%20%26%26%20Teardown.png)

---

## Deliverables & Short-Answer Questions

### Q1. Explain the difference between authentication and authorization using Tasks 1 and 3.
**Answer:**
- **Authentication (AuthN)** verifies identity ("Who are you?"). In **Task 1**, HTTP Basic Authentication (`htpasswd`) verified that the client provided valid credentials (`student:P@ssw0rd!`). The server checked the presented identity and granted entry (HTTP `200 OK`) or rejected unauthenticated requests (HTTP `401 Unauthorized`).
- **Authorization (AuthZ)** determines permissions ("What are you allowed to do?"). In **Task 3**, Kubernetes RBAC (`dev-role`) evaluated what actions the authenticated identity (`system:serviceaccount:app:dev`) was permitted to perform. Even though the service account was recognized by the cluster, authorization rules permitted `list pods` (**yes**) while prohibiting unauthorized actions like `create deploy` (**no**) and `delete pods` (**no**).
- **Summary:** Authentication validates identity at the perimeter, whereas Authorization enforces the Principle of Least Privilege on resources inside the perimeter.

---

### Q2. Why is MFA so effective, and which attacks does it defeat?
**Answer:**
- **Effectiveness:** Multi-Factor Authentication (MFA) requires two or more independent authentication factors from different categories: *something you know* (password) + *something you have* (TOTP authenticator app / hardware token). In **Task 2**, TOTP dynamically calculated a 6-digit passcode based on a shared secret and a 30-second time window (`oathtool --totp`).
- **Attacks Defeated:**
  1. **Credential Stuffing & Password Reuse Attacks:** Stolen passwords from third-party breaches are useless without the live 30-second TOTP token.
  2. **Brute Force & Dictionary Attacks:** Automated password guessing cannot bypass the secondary dynamic factor.
  3. **Phishing (Asynchronous):** Captured passwords cannot grant access later because the TOTP code expires rapidly.
  4. **Keylogging:** Recorded passwords remain insufficient for unauthorized login.

---

### Q3. How does network segmentation limit the damage of a compromised web server?
**Answer:**
- **Mechanism:** Network segmentation isolates network segments into restricted broadcast domains. In **Task 4**, `frontend-net` was separated from `backend-net`.
- **Limiting Damage (Preventing Lateral Movement):** If an attacker successfully exploits a vulnerability in the public-facing `web` container, the attacker gains control of a container attached strictly to `frontend-net`. Because `web` has no network interface on `backend-net` and no IP routing exists between them, direct network connections to `db:6379` fail (`curl` returned `BLOCKED`). The attacker cannot directly access, exfiltrate, or compromise the database tier, containing the incident to the web tier.

---

### Q4. What does a default-deny firewall policy achieve, and how does it relate to cloud security groups?
**Answer:**
- **Achievement of Default-Deny (`iptables -P INPUT DROP`):** Default-Deny establishes a Zero-Trust baseline where all incoming network packets are dropped unless matched by an explicit allow rule (`iptables -A INPUT -p tcp --dport 443 -j ACCEPT`). It ensures that unapproved, rogue, or backdoored network services running on unlisted ports are completely inaccessible from the outside network.
- **Relation to Cloud Security Groups:** Cloud Infrastructure Security Groups (e.g., AWS Security Groups, Azure Network Security Groups, GCP Firewall Rules) operate on the exact same default-deny principle:
  - All inbound traffic is denied by default.
  - Security engineers must define explicit inbound allow rules (specifying port, protocol, and source IP).
  - Both mechanisms enforce network-level least privilege to minimize instance attack exposure.

---

### Q5. List the hardening measures you applied and the attack surface each one removes.
**Answer:**
The following five hardening measures were implemented in **Task 6** on the `hardened` container (`nginxinc/nginx-unprivileged`):

1. **Non-Root Execution (`--user 1000:1000`):**
   - *Attack Surface Removed:* Prevents container processes from running as UID 0 (root). If an application vulnerability leads to remote code execution, the attacker operates as an unprivileged user and cannot modify system files or perform root-level container escapes.
2. **Read-Only Root Filesystem (`--read-only`):**
   - *Attack Surface Removed:* Prevents malicious actors from writing binaries, uploading web shells, modifying system configurations (`/etc`), or modifying application binaries. Writable space is restricted strictly to an ephemeral in-memory mount (`--tmpfs /tmp`).
3. **Dropped All Linux Capabilities (`--cap-drop=ALL`):**
   - *Attack Surface Removed:* Strips default Linux kernel privileges (such as `CAP_NET_RAW`, `CAP_SYS_ADMIN`, `CAP_CHOWN`). This blocks kernel exploitation vectors, raw packet sniffing, and privilege escalation techniques.
4. **No New Privileges (`--security-opt no-new-privileges`):**
   - *Attack Surface Removed:* Prevents child processes from gaining elevated permissions via `setuid` or `setgid` executables (e.g., `sudo`, `su`).
5. **Image Vulnerability Scanning (`aquasec/trivy`):**
   - *Attack Surface Removed:* Detects known Common Vulnerabilities and Exposures (CVEs) and outdated package libraries in container base images prior to deployment, allowing proactive patching before deployment.

---

## Security Best-Practices Checklist

| Security Control | Implementation Method | Status |
| :--- | :--- | :---: |
| **Service Authentication** | HTTP Basic Auth (`.htpasswd` on Nginx) | [X] Verified |
| **Multi-Factor Authentication** | TOTP 6-Digit Code Generation (`oathtool`) | [X] Verified |
| **Authorization / RBAC** | Kubernetes Role & RoleBinding (`dev-role`, `dev-rb`) | [X] Verified |
| **Network Segmentation** | Docker Isolated Networks (`frontend-net`, `backend-net`) | [X] Verified |
| **Default-Deny Firewall** | Host iptables rule (`INPUT DROP`, allow 443) | [X] Verified |
| **Container Hardening** | Non-root, read-only rootfs, `--cap-drop=ALL` | [X] Verified |
| **Vulnerability Scanning** | Image CVE Inspection using Aqua Security Trivy | [X] Verified |

---

## Expansion & Advanced Security Topics

1. **Web Application Firewall (WAF / ModSecurity):**
   - Place an OWASP ModSecurity WAF reverse proxy in front of the web tier to inspect HTTP payload headers and body content, blocking SQL Injection (SQLi), Cross-Site Scripting (XSS), and Remote Code Execution (RCE) patterns.
2. **Automated Intrusion Prevention (fail2ban):**
   - Monitor Nginx access and authentication failure logs to automatically dynamically inject `iptables` drop rules for client IP addresses exceeding failed login thresholds.
3. **Service Mesh Zero-Trust Network (Istio mTLS):**
   - Implement Istio service mesh across Kubernetes pods to enforce strict mutual TLS (mTLS) encryption and cryptographic workload identity verification (SPIFFE/SPIRE) between microservices.
4. **Distroless Base Images:**
   - Transition Dockerfiles from standard Linux distributions to Google Container Tools *distroless* base images (which omit package managers, shells, and standard binaries), further reducing image CVE count and execution surface.

---
*Report compiled for UniKL MIIT IKB42603 Cloud Computing Security Essentials — Lab 4.*
