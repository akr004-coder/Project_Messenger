# Security Requirements and Threat Notes

## Authentication
- Argon2id password hashing with reviewed parameters.
- Rate-limit login, ID lookup, QR redemption, and recovery attempts.
- Use secure session/token handling and TLS.
- Avoid account enumeration through ID lookup and login errors.
- Recovery credentials must be high entropy, shown safely, and revocable/rotatable where feasible.

## End-to-end encryption
- Use established protocols and maintained libraries.
- Never transmit or persist plaintext message content on the server.
- Private keys remain on clients and use OS-protected storage.
- Plan device linking, key changes, group key rotation, and recovery before launch.
- Treat channels as a separate cryptographic design problem.

## QR safety
- QR codes must not contain passwords, private keys, or long-lived bearer secrets.
- Prefer short-lived, single-use or limited-use opaque tokens.
- Store token hashes server-side; support revocation and rate limits.

## Media
- Encrypt before upload.
- Require authenticated authorization for each view.
- Use short-lived access and private object storage.
- Disable ordinary download/save UI, while acknowledging that capture cannot be fully prevented.
- Apply expiry to object versions, thumbnails, derivatives, and temporary caches.

## Retention and deletion
- Set immutable expiry deadlines when messages are accepted.
- Enforce a maximum configurable retention of 30 days.
- Enforce absolute deletion deadline of 90 days across all platform-controlled storage.
- Test backup expiry, replicas, logs, caches, and restore procedures.
- Do not promise deletion from recipient screenshots, external captures, or unmanaged device copies.

## Client capture controls
- Android: use secure-window controls on protected screens where supported.
- Web: explain limitations; do not claim browser screenshot blocking.
- Hide notification content by default or make it configurable.
- Blur app-switcher previews where platform APIs allow.

## Governance
- Complete threat modelling and independent security review before public launch.
- Define abuse reporting, blocking, moderation, incident response, and lawful request procedures.
- Publish a clear privacy policy and data retention schedule.
