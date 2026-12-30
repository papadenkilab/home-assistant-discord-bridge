## 1.4.0

- Per-member posting tokens (`member_tokens` option, JSON list with
  SHA-256 token hashes): `/send` and `/send_file` accept
  `X-Discord-Bridge-Token` and append the member signature
  server-side, including attachment-only posts. Member tokens
  cannot read the queue or use the management API.
- `internal_token` option identifies the integration (owner path).
  With `require_member_token_for_send` on, plain queue-token sends
  are refused with 403, so posting cannot bypass member
  attribution/signature by calling the add-on directly.
- Queue-token sends are signed with `owner_signature_name` (or
  "owner" when members are configured).
- Tests 41 (stubbed).

## 1.3.2

- Fix forum posting: discord.py's ForumChannel has no `create_post`
  method (that name does not exist in discord.py 2.4); use
  `create_thread`, which is the actual API. This was the real cause
  of the forum-create failures in 1.2.0-1.3.1 (previously hidden by
  the bare HTTP 500). Covered by new fake-forum tests.

## 1.3.1

- `/send` and `/send_file` now return Discord errors (403/404/502
  with detail) instead of a bare HTTP 500, and accept forum tags:
  `tags` (names or IDs) for forum posts, resolved against the
  forum's available tags. Unknown tags return 400 with the list of
  available tag names, which also covers forums that require a tag
  on every new post.

## 1.3.0

- New `GET /threads` (token auth): lists active threads and archived
  forum posts (forum posts are threads). Read a post's messages and
  attachments with `GET /history?channel_id=<thread id>`.
- `GET /history` attachment entries now include the CDN `url`.

## 1.2.0

- Forum channels: `POST /send` and `POST /send_file` now create a
  forum post (thread) when the target channel is a forum channel,
  instead of failing. The post title comes from the new optional
  `title` field, or from the first line of the content.

## 1.1.0

- Inbound attachments: files attached to queued messages are now
  downloaded to the add-on data directory (25 MB per-file cap) and
  listed in `GET /pending`; fetch the bytes with
  `GET /attachments/{message_id}/{index}` (token auth). Stored files
  are removed by the retention cleanup together with their message.
- `GET /history` results now include attachment metadata.

## 1.0.0

- Initial public release.
- Includes file attachment sending via `POST /send_file` (one file, max 25 MB).
