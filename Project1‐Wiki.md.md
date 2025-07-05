
# Project1 Wiki1 - TCP Handshake

This page demonstrates the **TCP 3-Way Handshake** process using Mermaid syntax.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: SYN
    Server->>Client: SYN-ACK
    Client->>Server: ACK
