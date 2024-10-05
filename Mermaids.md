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
    AuthN->>Norn: POST /internal/rba/v1/assess
    Norn->>AuthN: <assessment bond>
    AuthN->>AccountsUI: <idp session>
```
