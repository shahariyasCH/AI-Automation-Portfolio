# Architecture Overview

```mermaid
flowchart TD
  A[Webhook] --> B[Validate + Deduplicate]
  B --> C{Valid input?}
  C -- No --> V[400 Validation Response]
  C -- Yes --> D{Project}
  D --> M[Meta Ads Audit Demo]
  D --> P[Appointment Demo]
  D --> S[Instagram/Facebook Bot Demo]
  M --> R1[Structured audit response]
  P --> R2[Demo booking response]
  S --> R3[Intent + reply response]
```

Each standalone workflow follows the same pattern: Webhook → validation/deduplication → validation branch → project logic → success or processing-error response.
