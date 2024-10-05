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
    AuthN->>AccountsUI: <profile bond>
    Note over AuthN,AccountsUI: profile bond contains a desc of user client info
    AccountsUI->>AuthN: POST /public/account/v1/login (lwr login)
    AuthN->>AccountsUI: <idp session>
```
