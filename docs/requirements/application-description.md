# Application Description and Product Requirements

## Product
Project Messenger (working title) is a privacy-first messaging platform for pseudonymous communication without mandatory phone numbers or email addresses.

## Vision
Enable people to communicate through system-generated identities while minimizing collection and retention of personal information.

## User identity
- Each individual account receives a unique, randomly generated, non-sequential ID at registration.
- Login uses that ID and a password.
- Passwords are stored as Argon2id hashes.
- A recovery credential is generated because email/SMS recovery is not available.
- The public profile contains an optional avatar, display name, and biography.
- Account IDs are hidden from other users by default after connection.

## Discovery and connection
- Users can connect by entering a unique account ID or scanning a QR code.
- QR codes use opaque, expiring, revocable connection tokens.
- A connection request must be accepted before private messaging begins.
- Users can reject, block, and report unwanted contact.

## Communication
- Private one-to-one conversations.
- Groups with unique group IDs, roles, and membership management.
- Channels with unique channel IDs, visibility and publishing permissions.
- Real-time messaging.
- Encrypted media for in-app viewing.

## Privacy requirements
- End-to-end encryption is a core requirement for private conversations and groups.
- The server must not hold message plaintext or users' private encryption keys.
- Message lifetime is configurable between 4 hours and 30 days.
- The platform must enforce an absolute 90-day deletion deadline.
- Deletion applies to ciphertext, media, caches, replicas, and backups under documented lifecycle policies.
- No permanent chat history by default.
- Media should not have an ordinary download/save control.
- Screenshot/screen-recording restrictions are best-effort and platform-specific, never a guarantee.

## Non-goals for initial release
- Phone-number or email-based discovery.
- Public real-name directory.
- Guaranteed screenshot prevention.
- Custom cryptographic protocol design.
- Native Android release before core web architecture is validated.

## Provisional product decisions
- Web-first development.
- React + Vite frontend.
- FastAPI backend.
- PostgreSQL database.
- Dark premium interface.
- Final brand name is undecided.
