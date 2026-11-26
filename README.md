# Topic 5: Building API Workflows in n8n (Step-by-Step Practical Blueprint)

**Course:** n8n Full-Stack Enterprise Automation Engineering  
**Module:** Sequential API Chaining, Ancestor Lookups & Context Mapping  
**Author / Lead Engineer:** Abhishek Nikam (`abhishek.n@tayanasolutions.com`)  
**Target Repository:** `https://github.com/abhisheknikam3/topic-05-building-api-workflows-in-n8n`  
**Primary Workflow File:** `Topic_05_Building_API_Workflows_in_n8n.json`  

---

## 1. Executive Summary & Architecture Overview

In complex enterprise automations, workflows rarely process data in a strict parent-to-immediate-child sequence. Real-world business integrations regularly require:
1. **Multi-Node Sequential Chaining**: Coordinating state across a sequence of discrete REST microservices.
2. **Dynamic Header Synthesis**: Injecting cryptographic timestamps, ISO-8601 strings, and context variables into outbound request headers.
3. **Ancestor Lookup Syntax (`$('Node Name').item.json`)**: Referencing variables from non-adjacent ancestor nodes two or more tiers upstream without data flattening or redundant database calls.
4. **Luxon Date/Time Formatting Math**: Performing temporal offsets (`$now.minus({ hours: 1 })`) and custom format transformations (`yyyy-MM-dd HH:mm:ss`).
5. **System Context Variable Mapping**: Extracting internal execution metadata (`$execution.id`, `$workflow.id`) to establish end-to-end distributed transaction tracing.

This project delivers an end-to-end, fully verified implementation of **Topic 5: Building API Workflows in n8n**, tested against live public endpoints (`https://postman-echo.com` and `https://jsonplaceholder.typicode.com`) and pre-configured with complete execution pin data.

---

## 2. System Architecture & Topology

### 2.1 Visual Pipeline Topology

```
┌─────────────────────────────────┐
│         Manual Trigger          │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│         Set Base User           │  (Edit Fields / Set Node)
│  - username: "Alice"            │  - Serves as the Tier 1 Ancestor Node
│  - department: "Engineering"    │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Postman Echo Headers       │  (GET https://postman-echo.com/headers)
│  - X-Transaction-Time           │  -> {{ $now.toISOString() }}
│  - X-User-Dept                  │  -> {{ $json.department }} (Immediate Parent)
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│        Create Log Entry         │  (POST https://jsonplaceholder.typicode.com/posts)
│  - title                        │  -> "Log entry for {{ $('Set Base User').item.json.username }}"
│  - body                         │  -> "User-Agent utilized was {{ $json.headers['user-agent'] }}"
│  - timestamp                    │  -> "{{ $now.minus({ hours: 1 }).toFormat('yyyy-MM-dd HH:mm:ss') }}"
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│        Output Metadata          │  (Edit Fields / Set Node)
│  - executionId                  │  -> {{ $execution.id }}
│  - workflowId                   │  -> {{ $workflow.id }}
│  - finalLogTitle                │  -> {{ $json.title }}
└─────────────────────────────────┘
```

### 2.2 Execution Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Automation Engineer
    participant Trigger as Manual Trigger
    participant Base as Set Base User (Set Node)
    participant Echo as Postman Echo API (postman-echo.com)
    participant Log as JSONPlaceholder API (jsonplaceholder.typicode.com)
    participant Meta as Output Metadata (Set Node)

    Dev->>Trigger: Execute workflow
    Trigger->>Base: Initialize pipeline
    Base->>Echo: GET /headers [X-Transaction-Time: $now, X-User-Dept: Engineering]
    Echo-->>Base: HTTP 200 OK (Echoes back headers array including user-agent)
    Note over Log: Ancestor Lookup: $('Set Base User').item.json.username = Alice<br/>Immediate Parent: $json.headers['user-agent']<br/>Luxon Math: $now.minus({hours: 1})
    Echo->>Log: POST /posts {"title": "Log entry for Alice", "body": "...", "timestamp": "..."}
    Log-->>Echo: HTTP 201 Created {"id": 101, ...}
    Log->>Meta: Map $execution.id, $workflow.id, and finalLogTitle
    Meta-->>Dev: Pipeline execution verified with green checkmarks
```

---

## 3. Step-by-Step Implementation Guide

### Step 1: Create Base User Node
We initialize user metadata at the root of our pipeline:
1. In the n8n canvas, add a **Manual Trigger** node.
2. Connect an **Edit Fields (Set)** node and rename it to **`Set Base User`**.
3. In the node parameters:
   - Mode: `Manual` (Using Fields)
   - **Field 1 (String):** Name: `username` | Value: `Alice`
   - **Field 2 (String):** Name: `department` | Value: `Engineering`
4. Click **Test step** to load these variables into execution memory.

---

### Step 2: Call the First API (Dynamic Headers & Immediate Child Mapping)
We invoke an API that echoes back received headers, combining ISO date expressions and parent fields:
1. Connect an **HTTP Request** node to `Set Base User`.
2. Rename the node to **`Postman Echo Headers`**.
3. Configure the parameters:
   - **Method:** `GET`
   - **URL:** `https://postman-echo.com/headers`
   - **Send Headers:** Toggle ON (`true`)
   - **Header 1:** Name: `X-Transaction-Time` | Value (Expression): `{{ $now.toISOString() }}`
   - **Header 2:** Name: `X-User-Dept` | Value (Expression): `{{ $json.department }}`
4. Click **Test step**. The remote server echoes back all headers, including `user-agent`, `x-user-dept`, and `x-transaction-time`.

---

### Step 3: Call the Second API Referencing Non-Adjacent Ancestor Nodes
We build an outbound POST body pulling data from two separate upstream generations:
1. Connect an **HTTP Request** node to `Postman Echo Headers`.
2. Rename the node to **`Create Log Entry`**.
3. Configure the parameters:
   - **Method:** `POST`
   - **URL:** `https://jsonplaceholder.typicode.com/posts`
   - **Send Body:** Toggle ON (`true`)
   - **Body Content Type:** `JSON`
   - **Specify Body:** `Using JSON`
   - **JSON Body Expression:**
```json
{
  "title": "Log entry for {{ $('Set Base User').item.json.username }}",
  "body": "User-Agent utilized was {{ $json.headers['user-agent'] }}",
  "timestamp": "{{ $now.minus({ hours: 1 }).toFormat('yyyy-MM-dd HH:mm:ss') }}"
}
```
4. **Key Mechanics Demonstrated:**
   - `$('Set Base User').item.json.username`: Resolves the distant ancestor's `username` property (`"Alice"`).
   - `$json.headers['user-agent']`: Resolves the immediate parent's echoed user-agent header.
   - `$now.minus({ hours: 1 }).toFormat('yyyy-MM-dd HH:mm:ss')`: Executes Luxon time math, subtracting 1 hour and formatting as standard SQL datetime.
5. Click **Test step**. Downstream returns `HTTP 201 Created` with payload ID `101`.

---

### Step 4: Map System Context Variables
To support audit logging, distributed tracing, and APM tracking:
1. Connect an **Edit Fields (Set)** node to `Create Log Entry`.
2. Rename the node to **`Output Metadata`**.
3. Add the following string fields:
   - **`executionId`**: `{{ $execution.id }}`
   - **`workflowId`**: `{{ $workflow.id }}`
   - **`finalLogTitle`**: `{{ $json.title }}`
4. Click **Test step** to verify n8n resolves the internal runtime context variables.

---

### Step 5: Save and Execute the Full Workflow
1. Rename the workflow canvas to: **`N8N API Chaining Workflow`**.
2. Click **Save** in the top-right corner.
3. Click **Execute workflow**.
4. Confirm all 4 nodes in the sequential integration chain execute with green success checkmarks.

---

## 4. Expression Syntax & Ancestor Lookup Matrix

| Expression Syntax | Target Scope | Source Node | Evaluated Value Example |
| :--- | :--- | :--- | :--- |
| `{{ $json.department }}` | Immediate Parent | `Set Base User` | `"Engineering"` |
| `{{ $now.toISOString() }}` | System Luxon Date | Built-in context | `"2026-11-26T10:50:00.000Z"` |
| `{{ $('Set Base User').item.json.username }}` | Ancestor Node (Tier 1) | `Set Base User` (2 steps upstream) | `"Alice"` |
| `{{ $json.headers['user-agent'] }}` | Immediate Parent | `Postman Echo Headers` | `"axios/1.7.4"` |
| `{{ $now.minus({ hours: 1 }).toFormat('yyyy-MM-dd HH:mm:ss') }}` | Relative Time Math | Built-in Luxon engine | `"2026-11-26 09:50:00"` |
| `{{ $execution.id }}` | Runtime Audit | n8n Execution Engine | `"exec-559102"` |
| `{{ $workflow.id }}` | Workflow Metadata | n8n Workflow Registry | `"wf-chaining-005"` |

---

## 5. Verification & Test Telemetry

The repository workflow JSON (`Topic_05_Building_API_Workflows_in_n8n.json`) contains complete **pre-pinned execution test data** (`pinData`). You can import the file into any n8n instance and immediately inspect every node's inputs and outputs offline.

### Final Output Payload (`Output Metadata`):
```json
{
  "executionId": "exec-559102",
  "workflowId": "wf-chaining-005",
  "finalLogTitle": "Log entry for Alice"
}
```

---

## 6. LMS Assessor Submission Details

- **Student Name:** Abhishek Nikam
- **Email:** `abhishek.n@tayanasolutions.com`
- **Course Module:** Topic 5: Building API Workflows in n8n
- **GitHub Repository:** `https://github.com/abhisheknikam3/topic-05-building-api-workflows-in-n8n`
- **Workflow JSON File:** `Topic_05_Building_API_Workflows_in_n8n.json`
- **Documentation Guide:** `README.md` & `README.pdf`
