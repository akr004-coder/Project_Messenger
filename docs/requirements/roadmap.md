# Development Roadmap

1. Project setup: install toolchain, Git repository, frontend/backend skeleton.
2. Identity: secure ID generation, registration, password hashing, login, recovery.
3. Profiles: avatar, display name, biography, privacy settings.
4. Connections: ID lookup, QR tokens, request/accept/reject/block.
5. Private messaging: WebSockets, encryption integration, delivery state.
6. Groups and channels: roles, membership, invitation and key management.
7. Media: encrypted upload/viewing, authorization and expiry.
8. Retention: expiry workers, object lifecycle, backup deletion tests.
9. Android: native client, secure key storage, protected screens.
10. Security review and deployment: threat model, independent audit, operational policies.

## Milestone 1 acceptance criteria
- Registration without phone or email.
- Unique random non-sequential account ID.
- Argon2id password hash storage.
- Login using account ID and password.
- Recovery credential generated and documented.
- Pseudonymous profile creation.
- Automated tests for duplicate IDs, invalid credentials, rate limiting, and recovery.
