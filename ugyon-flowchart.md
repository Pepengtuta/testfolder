# Ugyon / OBILAK — System Flowchart

## 1. Master System Flowchart (End-to-End)

```mermaid
flowchart TD
    Start([Start]) --> Login["Login (Web or Flutter App)"]
    Login --> AuthCheck{"Valid credentials &\nActive account?"}
    AuthCheck -- No --> LoginErr["Show Error / Reject"] --> Login
    AuthCheck -- Yes --> RoleRoute{"Check User Role"}

    %% Barangay Path
    RoleRoute -- "Barangay\n(BHERT / Captain)" --> BrgyAction["Create Incident Report\n(GPS, Impact, Road, Media)"]
    BrgyAction --> NetCheck{"Internet\nAvailable?"}
    NetCheck -- "No (Mobile)" --> OfflineQ["Save to SQLite Queue\n(with client_uuid)"]
    OfflineQ --> Reconnect["Auto-Sync on Reconnect\n(Idempotent Retry)"] --> SaveDB
    NetCheck -- Yes --> SaveDB[("Save to MySQL\nStatus: Pending\n+ Log Status")]

    SaveDB --> CaptGate{"Barangay Captain\nReview"}
    CaptGate -- Dismiss --> EndDismiss([End: Dismissed])
    CaptGate -- "Forward to PCF" --> MdrAck["MDR Must Acknowledge\n(Status: Under MDR Review)"]

    %% PCF / MDR Path
    RoleRoute -- "PCF / MDR" --> MdrAck
    MdrAck --> MdrDecision{"MDR Action"}
    MdrDecision -- "Verify / Respond" --> MdrAct["Status: Verified / Responding"]
    MdrDecision -- Dismiss --> EndDismiss
    MdrDecision -- "Refer to PHO" --> PhoAck["PHO Must Acknowledge\n(Status: Under PHO Review)"]

    %% PHO / PDRRMO Path
    RoleRoute -- "PHO / PDRRMO" --> PhoAck
    PhoAck --> PhoDecision{"PHO Action"}
    PhoDecision -- Respond --> PhoResp["Status: Responding"]
    PhoDecision -- Resolve --> EndResolved([End: Resolved])
    PhoDecision -- Dismiss --> EndDismiss

    %% Observer & Superadmin Paths
    RoleRoute -- "Mayor / Governor\n(Read-Only Observer)" --> ViewDash["View Scoped Dashboard,\nMap & Pledge Assistance"]
    RoleRoute -- "Superadmin" --> AdminOps["Manage Users & View\nAudit Logs / System Data"]
```

---

## 2. Secondary Flow: Evacuation Assistance Lifecycle

```text
Center Declares Needs (evac_center_needs)
   │
   ▼
Donor / Mayor / Governor Pledges (Status: Pledged)
   │
   ▼
Donor Marks Sent (Status: Sent)
   │
   ▼
Marked Delivered (Status: Delivered)
   │
   ▼
Barangay Captain/Secretary Confirms Receipt (records received_at & qty_received)
```

---

## 3. Defense Q&A — Common Flowchart Questions

| What the panelist might challenge | Answer |
|---|---|
| **Where does the offline mobile report go if the internet is down?** | Saved locally to the SQLite Queue (`offline_report_sync.dart`) with a `client_uuid`. It auto-syncs when connectivity returns, and `create_incident.php` uses `client_uuid` for idempotency so retries never create duplicates. |
| **Can the MDR or PHO skip directly to 'Verified' or 'Resolved'?** | No. `api/update_status.php` enforces an acknowledgment gate: `Forwarded to PCF` must transition to `Under MDR Review` first, and `Referred to PHO` must transition to `Under PHO Review` first. |
| **What stops a Mayor or Governor from editing or deleting reports?** | They are routed to the Read-Only Observer path (`is_readonly_role()` in `functions.php` and `api/update_status.php`). They can view dashboards/maps and pledge assistance, while operational mutations are blocked server-side. |
| **Do the Web and Mobile apps follow the exact same backend path?** | Both share the same MySQL database (`capstone`). The Web dashboard uses PHP sessions + `app/*` handlers (`mysqli`), while Flutter uses JSON endpoints in `api/*`. Workflow gates are enforced in both paths. |

