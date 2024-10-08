# Draw

```mermaid
---
title: Hello Title
config:
  theme: dark
---
sequenceDiagram
    AccountsUI->>AuthN: get the users profile bond
    Note over AccountsUI,AuthN: GET /auth/v3/rba/profile/metadata
    activate AuthN
    AuthN->>Norn: GET /internal/rba/v1/profile/metadata
    activate Norn
    Norn->>AuthN: <profile bond>
    deactivate Norn
    AuthN->>AccountsUI: <profile bond>
    Note over AuthN,AccountsUI: profile bond contains a desc of user client info
    %% Note right of AccountsUI: profile bond contains a<br/> desc of user client info
    deactivate AuthN
    AccountsUI->>AuthN: user submits user/pass to lwr login
    Note over AccountsUI, AuthN: POST /public/account/v1/login<br/>Header `Norn-Meta`: <profile bond>
    activate AuthN
    AuthN-->>AuthN: verify username/password
    AuthN-->>AuthN: check if ooba is enabled
    AuthN-->>AuthN: if ooba enabled and not enrolled, return sms and phone enroll ensues
    AuthN->>Norn: POST /internal/rba/v1/assess
    activate Norn
    Norn->>AuthN: <assessment bond>
    deactivate Norn
    AuthN->>AccountsUI: <idp session>
    deactivate AuthN
```
