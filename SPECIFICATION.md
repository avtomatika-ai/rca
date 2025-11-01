# **RCA Technical Specification**

## 📚 **1. Terminology**

* **Orchestrator:** An authority that manages state and decision logic for a set of tasks.  
* **Worker:** A stateless execution unit that polls for tasks.  
* **Blueprint:** A definition of a Finite State Machine (FSM) representing a business process. It can be defined via **Code DSL** (e.g., Python decorators, as seen in *Avtomatika*) or **Serialization Formats** (JSON/YAML).  
* **Job:** A single running instance of a Blueprint.

## 📡 **2. Communication Protocol**

RCA mandates a **Worker-Initiated** connection model.

### **2.1. The "Next Task" Loop (Long-Polling)**

The Worker MUST perform a GET request to an Orchestrator to signify readiness.  
**Endpoint:** GET /\_worker/workers/{worker\_id}/tasks/next

* **Headers:** X-Worker-Token: \<token\>  
* **Behavior:**  
  * **If a task is ready:** Return 200 OK immediately with the Task Payload.  
  * **If no task:** Hold the connection open (Long-Polling) for a configured timeout (e.g., 30s).  
  * **If timeout occurs:** Return 204 No Content. The Worker MUST reconnect immediately.

### **2.2. Task Execution Payload**

An Orchestrator MUST provide a payload containing:

* job\_id: UUID of the process.  
* task\_type: String identifier for the handler.  
* params: Dictionary of input arguments or references to offloaded payloads (e.g., S3 URIs).

## ⚙️ **3. State Machine Logic**

RCA relies on **Blueprint-Driven Execution**.

### **3.1. Blueprint Structure**

Regardless of the definition format (Code or JSON), a compiled Blueprint MUST conceptually contain:

* **States:** A list of valid steps in the process.  
* **Transitions:** Logic defining movement between states based on Worker results (e.g., success, failure, or custom statuses).

### 3.2. Aggregation Pattern

To support parallel execution, an Orchestrator MUST support an "Aggregator" state mechanism. This state waits for multiple child tasks (Fan-Out) to complete before proceeding (Fan-In), collecting all results into a single context.  

## Scalability & High Availability
The RCA pattern supports horizontal scaling and high availability.
*   **Multiple Orchestrators:** A worker can be configured to connect to multiple, independent orchestrators. This allows for federation and decentralization of control.
*   **Orchestrator Clustering:** For centralized deployments, multiple orchestrator instances can also be run in a cluster. In such a setup, the instances would typically require a shared state mechanism.

The specific methods for service discovery and load balancing are implementation details outside the scope of this specification.
*This specification is maintained by the authors of the RCA Protocol.*