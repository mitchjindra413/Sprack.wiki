# Authorization Flow - Frontend PKCE
```mermaid
sequenceDiagram
    participant User
    participant Client as React Client
    participant AuthServer as Authorization Server
    participant ResServer as Resource Server

    User->>Client: User requests sign in
    Client->>User: Tell the Authorization Server you allow me to do this action
    User->>AuthServer: User provides credentials to verify identity
    AuthServer->>Client: Permission to client to access info for user
    Client->>AuthServer: Request id token
    AuthServer->>Client: Return token
    Client->>ResServer: Access resources with id token
    ResServer->>Client: Provide resources
```