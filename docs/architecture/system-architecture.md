# System Architecture

## High-level components
1. Web client (React/Vite; TypeScript recommended).
2. Future Android client (Kotlin).
3. FastAPI backend over HTTPS and WebSockets.
4. PostgreSQL for account/profile/relationship and message metadata.
5. Redis for ephemeral presence, rate limits, and background-job coordination.
6. Private object storage for encrypted media.
7. Expiration workers for message and media lifecycle enforcement.

## Trust boundaries
- Client devices encrypt and decrypt message content.
- Backend authenticates users, authorizes actions, routes ciphertext, and enforces expiry.
- Object storage holds encrypted media only.
- Private keys remain on user devices and should use platform-protected storage.
- Push notifications must not contain sensitive plaintext by default.

## Conceptual request flow
Client -> HTTPS/WSS -> FastAPI -> PostgreSQL/Redis/private object storage.
Background workers process expiry and storage lifecycle tasks.

## Cryptography
Use established, reviewed protocols and maintained libraries. Do not design a bespoke protocol. Select and document the protocol, identity/prekey lifecycle, device linking, group membership key rotation, recovery behavior, and forward-secrecy properties before implementing production messaging.

## Retention
Each accepted message gets a server-enforced expiry timestamp. Workers and storage lifecycle rules must remove expired content. Define how backups, replicas, caches, logs, and disaster recovery comply with the absolute 90-day deadline. A database TTL alone is insufficient.

## Screenshot and media controls
Android can apply secure-window protections to selected screens. Web screenshot prevention is not reliably enforceable. Media should be encrypted, authorization-gated, short-lived, and not exposed through permanent public URLs. External camera capture remains possible.
