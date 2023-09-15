Rancangan basis data aplikasi BIMA Online:

```mermaid
---
title: Basis Data BIMA Online
---
erDiagram
    Users ||--|{ Groups : masuk dalam
    Groups ||--|{ Privilleges : memiliki
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```