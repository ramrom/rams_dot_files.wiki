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
    Note over AccountsUI,AuthN: profile bond contains a desc of user client info
    AuthN->>AccountsUI: <profile bond>
```
