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
    AuthN->>AccountsUI: <profile bond>
    deactivate AuthN
    Note over AuthN,AccountsUI: profile bond contains a desc of user client info
    AccountsUI->>AuthN: POST /public/account/v1/login (lwr login)
    activate AuthN
    Note over AuthN: verify username/password
    Note over AuthN: check if ooba is enabled
    AuthN->>Norn: POST /internal/rba/v1/assess
    activate Norn
    Norn->>AuthN: <assessment bond>
    deactivate Norn
    AuthN->>AccountsUI: <idp session>
    deactivate AuthN
```
