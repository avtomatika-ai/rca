# **RCA Security Model: Zero Trust by Design**

Traditional orchestration often requires opening inbound ports on workers (SSH, HTTP listeners) so the central server can "push" commands. This creates a massive attack surface, especially when workers are distributed across hybrid clouds or private networks.  
RCA solves this via the **Reverse Command** pattern.

## 🛡️ **1. No Inbound Ports (NAT Traversal)**

RCA Workers act as **clients**, not servers.

* They initiate all connections outbound to an Orchestrator via HTTPS (Port 443).  
* **Benefit:** You do not need to configure port forwarding, open firewall ports, or set up VPNs to access your workers. A worker can run securely on a laptop in a coffee shop or deep inside a bank's VPC.

## 🔑 **2. Token-Based Authentication**

* **Worker Identity:** Each worker is assigned a unique ID and a secret token.  
* **Verification:** Each Orchestrator validates the X-Worker-Token header on every Long-Polling request.  
* **Granularity:** Tokens can be revoked individually, isolating compromised workers immediately.

## 🚚 **3. Payload Offloading**

To prevent an Orchestrator from becoming a bottleneck or a vector for data exfiltration:

* **Control Plane Only:** An Orchestrator handles metadata and commands (small payloads).  
* **Data Plane Separation:** Heavy payloads (images, datasets) are transferred directly between Workers and Object Storage (S3) using pre-signed URLs. An Orchestrator never sees the raw data, only the references.

## 🚦 **4. Quarantine & Reputation**

RCA protocols include mechanisms for:

* **Quarantining:** If a worker repeatedly fails tasks with PERMANENT\_ERROR, it is stopped from pulling new work.  
* **Reputation Tracking:** Each Orchestrator tracks success rates, ensuring sensitive tasks are routed only to trusted, high-reputation workers.