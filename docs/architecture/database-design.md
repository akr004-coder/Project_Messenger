# Conceptual Database Design

Use internal UUID primary keys and separate random public identifiers. Never expose sequential database IDs.

| Table | Key fields / purpose |
|---|---|
| users | internal id, public account_id, password_hash, status |
| profiles | user_id, display_name, avatar_ref, bio, visibility |
| devices | user_id, device metadata, public key metadata, revoked_at |
| user_keys | public identity/prekey metadata; no private keys |
| connection_requests | requester_id, recipient_id, status, expires_at |
| connections | user pair, accepted_at, status |
| qr_tokens | token_hash, owner_id, expires_at, revoked_at |
| conversations | id, type, retention_policy_id |
| conversation_members | conversation_id, user_id, role |
| messages | conversation_id, sender_id, ciphertext, created_at, expires_at |
| message_receipts | message_id, user_id, delivered_at, read_at |
| groups | public_group_id, owner_id, title, description, settings |
| group_members | group_id, user_id, role, joined_at, removed_at |
| channels | public_channel_id, owner_id, title, visibility, posting_policy |
| channel_members | channel_id, user_id, role |
| media_objects | object_ref, encrypted metadata, expires_at, deletion_state |
| retention_policies | scope, duration, policy version |
| blocks | blocker_id, blocked_id |
| reports | reporter_id, target_id, reason, status |

The final relational design must resolve conversation/group/channel membership overlap, key versioning, device identity, multi-device support, and channel encryption semantics before migrations are written.
