# How Live Tracking works (conceptual)

**Applies to:** Parents/Guardians (non-technical)

Live Tracking typically depends on three moving parts:
1. A GPS signal from the bus/device
2. Network connectivity to transmit updates
3. App logic to display location + calculate ETA

## Typical data flow
```mermaid
flowchart LR
  Bus[Bus GPS device] -->|location updates| Server[Tracking service]
  Server -->|latest position + ETA| ParentApp[Parent App]
  ParentApp --> Parent[Parent/Guardian]