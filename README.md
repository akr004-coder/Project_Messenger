# Project Messenger

**Working title:** Project Messenger  
**Document version:** 1.0  
**Status:** Product planning / pre-development  
**Initial target:** Responsive web application; native Android client planned  
**Development environment:** Local development with VS Code (provisional)  
**UI direction:** Dark premium interface (provisional)

> Communicate freely. Remain anonymous. Leave no unnecessary digital footprint.

## 1. Project overview

Project Messenger is a privacy-focused communication platform designed to let people communicate without requiring a phone number, email address, or real-world name. Each individual account receives a system-generated unique identifier. Users connect using that identifier or a QR code, subject to a connection-request and acceptance flow.

Users can create pseudonymous profiles with an avatar, public display name, and biography. The platform is planned to support private conversations, groups, and channels, with end-to-end encryption and configurable message retention.

This repository is a planning and scaffold package. It is not yet a functioning messaging application.

## 2. Core product principles

1. No mandatory phone number or email address.
2. Unique system-generated IDs for individual accounts, groups, and channels.
3. Login using account ID and password.
4. Account recovery through a securely generated recovery mechanism, not email/SMS.
5. Connect using unique ID or QR code.
6. Mutual consent before a private connection is established.
7. Pseudonymous public profiles: avatar, display name, and bio.
8. End-to-end encryption for private conversations and groups is a core security goal.
9. Message retention is configurable from 4 hours up to 30 days.
10. An absolute 90-day maximum deletion deadline is a hard product requirement, including temporary storage and backups where technically applicable.
11. In-app media viewing with no ordinary download/save feature.
12. Best-effort screenshot and screen-recording restrictions on supported platforms.

## 3. Main features

### Accounts and identity
- Create account without email or phone number.
- Generate a high-entropy, non-sequential unique account ID.
- Authenticate with ID and password.
- Store password hashes using Argon2id (never plaintext).
- Generate a recovery key or equivalent recovery credential.
- Allow profile avatar, public display name, and biography.
- Keep account ID hidden from connected users by default.

### Connections
- Search/resolve an account using its unique ID.
- Scan a user's QR code.
- QR codes contain an opaque, revocable, expiring connection token or reference—not passwords or private keys.
- Send, accept, reject, cancel, and block connection requests.
- Apply rate limits and anti-enumeration protections to ID lookup.

### Messaging
- Real-time private text messaging.
- Message replies and reactions.
- Optional typing and delivery/read indicators.
- Message editing/deletion policy to be finalized.
- Encrypted image/video attachments with in-app viewing.
- Voice messages and document previews are later-stage features.

### Groups
- Unique group ID.
- Group avatar, title, and description.
- Roles such as owner, admin, moderator, and member.
- Invitation through ID/QR or controlled invitation links.
- Membership changes must update group cryptographic keys.

### Channels
- Unique channel ID.
- Public/private discovery and membership settings.
- Admin-controlled publishing and moderation.
- Subscriber/member roles.
- Channel encryption and access model must be designed separately from one-to-one messaging.

### Privacy and retention
- Conversation retention setting selected from permitted durations (minimum 4 hours; configurable maximum 30 days).
- A message receives an expiry timestamp when accepted by the server.
- Retention changes must not silently extend already-issued expiry deadlines.
- Server-side expiry workers remove expired ciphertext and media objects.
- Define backup expiry, logs, caches, replicas, and disaster-recovery deletion behavior.
- No permanent message history by default.
- Notification previews should be hidden by default or user-configurable.
- Protected screens should use platform screenshot/screen-recording controls where supported.

## 4. Important privacy and security limitations

- Screenshot prevention cannot be guaranteed universally. Android can use secure-window protections in supported screens, but web browsers cannot reliably prevent screenshots, and an external camera can always capture a display.
- Removing a download button does not prevent all copying. Media should be encrypted, served through short-lived authorized access, and not exposed through permanent public URLs.
- End-to-end encryption means the server should not receive message plaintext or users' private encryption keys.
- Password authentication and message encryption are separate systems. A password hash is not an encryption key.
- Account recovery must be designed carefully: if a user loses all recovery material, encrypted history may be unrecoverable by design.
- Metadata (who connected, when, IP addresses, delivery times, group membership) can reveal information even when message content is encrypted. Minimize and document metadata collection.
- Do not invent a cryptographic protocol. Use audited, established protocols and obtain a specialist security review before public launch.
- A deletion deadline is a system-wide engineering requirement, not merely a database TTL. Backups, object storage versions, logs, caches, replicas, and user devices require explicit policies.

## 5. Proposed technology stack

### Web frontend
- React
- Vite
- TypeScript (recommended for maintainability)
- Tailwind CSS
- WebSocket client

### Backend
- Python
- FastAPI
- WebSockets
- SQLAlchemy
- Alembic migrations
- Pydantic

### Data and background processing
- PostgreSQL for accounts, profiles, relationships, group/channel metadata, and message metadata/ciphertext as appropriate.
- Redis for ephemeral presence, rate limiting, and job coordination.
- Background workers for message/media expiration.
- Private object storage for encrypted media.

### Security
- Argon2id password hashing.
- Cryptographically secure random ID/token generation.
- Established end-to-end encryption protocol and vetted libraries.
- Device-protected private keys.
- TLS in transit.
- Short-lived, authorization-checked media access.
- Security logging that avoids message content and secrets.

### Android (later milestone)
- Kotlin
- Android Jetpack libraries
- Android Keystore for device key protection
- FLAG_SECURE for supported protected screens
- Push notifications with no sensitive message content

## 6. Initial architecture

```text
Web client (React)              Android client (future)
        |                                |
        +---------- HTTPS / WSS ---------+
                         |
                 FastAPI backend
                         |
      +------------------+-------------------+
      |                  |                   |
 Authentication     Messaging/API      Group & channel
      |                  |                   |
      +------------------+-------------------+
                         |
       +-----------------+-------------------+
       |                 |                   |
   PostgreSQL          Redis          Private object storage
       |                 |                   |
 Account/profile     Presence, jobs     Encrypted media
 metadata            and rate limits
                         |
                Expiration workers
```

The backend routes encrypted payloads and enforces authorization/retention. Clients perform message encryption/decryption. Exact protocol and key lifecycle must be selected and reviewed before implementation.

## 7. Proposed repository structure

```text
Project_Messenger/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── features/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── assets/
│   │   └── styles/
│   └── README.md
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── security/
│   │   ├── websockets/
│   │   ├── workers/
│   │   └── config/
│   ├── tests/
│   └── README.md
├── database/
│   ├── migrations/
│   └── seeds/
├── android/                 # Future native client
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   └── monitoring/
├── scripts/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── api/
│   └── security/
├── .env.example
├── .gitignore
└── README.md
```

## 8. Initial data model (conceptual)

- `users`: internal primary key, public unique account ID, password hash, status, timestamps.
- `profiles`: user reference, display name, avatar reference, biography, visibility preferences.
- `devices`: user reference, device identity, public key metadata, revocation status.
- `user_keys`: public identity/prekey metadata; private keys remain on user devices.
- `connections`: accepted relationship state between users.
- `connection_requests`: requester, recipient, status, expiry.
- `qr_tokens`: token hash/reference, owner, expiry, revocation and usage status.
- `conversations`: conversation type, participants/metadata, retention policy.
- `messages`: conversation reference, sender, ciphertext, created time, expiry time, server status.
- `message_receipts`: delivery/read state, if enabled.
- `groups`: group ID, owner, title, description, settings.
- `group_members`: group/user references, role, membership status.
- `channels`: channel ID, owner, title, description, visibility and posting policy.
- `channel_members`: channel/user references and role.
- `media_objects`: encrypted object reference, size/type metadata, expiry, storage state.
- `retention_policies`: allowed duration and policy scope.
- `blocks`: blocker and blocked account references.
- `reports`: abuse report metadata and moderation status.

Use internal database primary keys separately from public IDs. Never expose sequential database IDs. Avoid storing plaintext messages, private keys, or unnecessary sensitive metadata.

## 9. Development roadmap

1. **Project setup:** install tools, initialize Git, create frontend/backend skeletons.
2. **Identity:** ID generation, registration, password hashing, login, recovery design.
3. **Profiles:** avatars, display names, biographies, privacy settings.
4. **Connections:** ID lookup, QR creation/scanning, request/accept/block.
5. **Private messaging:** WebSocket delivery, client-side encryption integration, message state.
6. **Groups and channels:** membership, roles, invitations, key rotation design.
7. **Media:** encrypted upload/viewing, short-lived access, storage controls.
8. **Retention engine:** expiry timestamps, deletion workers, backup and object lifecycle tests.
9. **Android:** native client, secure key storage, protected screens.
10. **Security and launch:** threat modelling, independent review, penetration tests, privacy policy, deployment.

## 10. Initial acceptance criteria

The first milestone is complete when:
- A user can register without an email address or phone number.
- The system issues a unique, non-sequential account ID.
- Passwords are stored only as secure hashes.
- The user can log out and log in using ID and password.
- A recovery credential is generated and its handling is documented.
- The user can create a pseudonymous profile.
- Automated tests cover duplicate ID prevention, invalid credentials, rate limits, and recovery flows.

## 11. Development resources

- VS Code: https://code.visualstudio.com/
- Python: https://www.python.org/downloads/
- Node.js: https://nodejs.org/
- Git: https://git-scm.com/
- PostgreSQL: https://www.postgresql.org/download/
- Docker: https://www.docker.com/products/docker-desktop/
- Postman: https://www.postman.com/downloads/
- Android Studio: https://developer.android.com/studio
- React: https://react.dev/
- Vite: https://vite.dev/
- Tailwind CSS: https://tailwindcss.com/docs
- FastAPI: https://fastapi.tiangolo.com/
- SQLAlchemy: https://docs.sqlalchemy.org/
- PostgreSQL docs: https://www.postgresql.org/docs/
- Redis docs: https://redis.io/docs/
- Signal specifications: https://signal.org/docs/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP API Security: https://owasp.org/www-project-api-security/
- Argon2 RFC 9106: https://www.rfc-editor.org/rfc/rfc9106

## 12. Decisions still to finalize

- Final product/brand name.
- Whether the web app and Android app launch together or sequentially (web-first is recommended).
- Exact retention presets and whether a conversation's policy is jointly selected.
- Group and channel creation permissions.
- Channel discovery and encryption model.
- Whether message editing, deletion-for-everyone, and read receipts are included in v1.
- Recovery-key format and account/device migration behavior.
- Hosting jurisdiction, data protection obligations, and operational budget.

## 13. Current status

**Status: Planning and scaffold only.** No production authentication, encryption, messaging, QR connection, media service, or deletion engine has been implemented. The next task is to set up the development environment and implement the identity system with tests.
