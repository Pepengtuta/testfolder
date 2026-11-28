# Ugyon / OBILAK — Simplified System Flowchart

```mermaid
flowchart LR
    A([Start: Login]) --> B{"Valid User?"}
    B -- No --> A
    B -- Yes --> C["Barangay Submits\nIncident Report"]

    C --> D{"Internet\nAvailable?"}
    D -- No --> E["Saved to Offline\nSQLite Queue"]
    E -- "Auto-sync\non reconnect" --> F[("MySQL Database\n(Pending)")]
    D -- Yes --> F

    F --> G["Barangay Captain\nReviews & Forwards"]
    G --> H["PCF / MDR\nAcknowledges & Verifies"]
    H --> I{"Needs Provincial\nHealth Action?"}
    I -- No --> J([Resolved / Dismissed])
    I -- Yes --> K["PHO / PDRRMO\nAcknowledges & Responds"]
    K --> J
```

## 30-Second Defense Explanation

1. **Authentication:** Users log in and are routed by their assigned role (`Barangay`, `PCF / MDR`, `PHO / PDRRMO`, `Observer`, or `Superadmin`).
2. **Offline-Tolerant Submission:** Barangays submit incident reports; if the mobile device is offline, the report is saved to a local SQLite queue (`client_uuid`) and auto-syncs once connectivity returns.
3. **Escalation & Acknowledgment Gates:** Every report enters MySQL as `Pending` and moves upward through server-enforced acknowledgment gates: **Barangay Captain → Municipal MDR → Provincial PHO → Resolved / Dismissed**.

