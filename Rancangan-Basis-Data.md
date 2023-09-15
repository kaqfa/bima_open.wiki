Rancangan basis data aplikasi BIMA Online:

```mermaid
---
title: Basis Data BIMA Online
---
erDiagram
    Users ||--|{ Groups : menjadi
    Groups ||--|{ Privilleges : memiliki
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```