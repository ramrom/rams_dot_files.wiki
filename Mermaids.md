# Draw

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```mermaid
sequenceDiagram
    AccountsUI->>AuthN: GET /auth/v3/rba/profile/metadata
    activate AuthN
    AuthN->>Norn: GET /internal/rba/v1/profile/metadata
    activate Norn
    Norn->>AuthN: <profile bond>
    deactivate Norn
    AuthN->>AccountsUI: <profile bond>
    Note over AuthN,AccountsUI: profile bond contains a desc of user client info
    deactivate AuthN
    AccountsUI->>AuthN: POST /public/account/v1/login (lwr login)<br/>(Norn-Meta header contains profile bond)
    activate AuthN
    Note over AuthN: verify username/password
    Note over AuthN: check if ooba is enabled
    Note over AuthN: if ooba enabled and not enrolled, return sms and phone enroll ensues
    AuthN->>Norn: POST /internal/rba/v1/assess
    activate Norn
    Norn->>AuthN: <assessment bond>
    deactivate Norn
    AuthN->>AccountsUI: <idp session>
    deactivate AuthN
```
