# UGR Messenger — product roadmap

This roadmap is based on publicly observable product capabilities and established messaging UX patterns from Telegram, WhatsApp, VK Messenger and MAX. It is not based on private source code: WhatsApp, VK and MAX do not publish their full production client/server implementations. Telegram publishes some client code, but its server-side production stack is not an open blueprint.

## Product principles
- Reliability before visual effects.
- Every visible control must have a working action and a clear loading, empty, success and error state.
- Keep existing accounts, conversations and message history. Prefer additive database migrations.
- Do not store secrets or private message content in analytics.
- Sensitive features must be enforced server-side with RLS/RPC, not only hidden in the UI.
- Mobile-first, accessible controls, keyboard support and graceful handling of weak networks.
- Never claim end-to-end encryption until key management, multi-device behavior, recovery and independent review are actually implemented.

## Top 20 capabilities, prioritized

| # | Capability | User value | Implementation notes |
|---|---|---|---|
| 1 | Search inside a conversation | Find old messages quickly | First client-side pass searches currently loaded history; next step is paginated server search and media filters. |
| 2 | Per-chat draft persistence | Never lose an unfinished message | Implemented locally per account and conversation; drafts stay on the current device. |
| 3 | Edit sent messages | Fix typos without sending corrections | Add edited_at, server-side ownership checks and an edited marker. |
| 4 | Delete for everyone | Remove a message from all participants | Server-authorized deletion/tombstone, clear time window and audit-safe behavior. |
| 5 | Forward messages | Share useful messages between chats | Preserve attribution, prevent accidental private-media leakage and support multi-select. |
| 6 | Chat folders and filters | Separate work, friends and groups | Saved filters, unread-only and custom ordering. |
| 7 | Archive and mute chats | Control noise without losing history | Per-user conversation settings, mute duration and archived state. |
| 8 | Unread markers and jump-to-first-unread | Resume conversations naturally | Stable read cursor per member, not only per-message polling. |
| 9 | Media and link gallery | Find photos, files and links | Indexed message types, thumbnails and paginated retrieval. |
| 10 | File sharing | Send documents, images and video | Storage limits, MIME validation, signed URLs and upload progress. |
| 11 | Polls and quizzes | Make group decisions | Server-side votes, anonymous/public mode and close time. |
| 12 | Scheduled messages | Send at the right time | Server scheduler, timezone-aware UI, cancel/edit before delivery. |
| 13 | Disappearing messages | Reduce long-term message retention | Conversation-level timer with server enforcement and clear participant notice. |
| 14 | Privacy controls | Choose who sees online status, read receipts and profile data | Per-user preferences enforced by database policies and RPCs. |
| 15 | Block and report | Stop abuse and spam | Server-side blocking, report workflow, rate limits and moderation audit. |
| 16 | Active sessions and device management | Revoke lost or old devices | Session inventory, remote sign-out and suspicious-login notices. |
| 17 | Groups with roles and invite links | Move beyond one-to-one chats | Membership roles, join approvals, invite expiry and moderation tools. |
| 18 | Voice/video calls | Real-time communication | WebRTC signaling, TURN infrastructure, call permissions and network fallback. |
| 19 | Message delivery queue and offline retry | Work on unstable connections | Idempotency keys, retry/backoff, optimistic UI and explicit failed-send state. |
| 20 | Backup and export | Keep control of personal data | User-triggered export, documented format, secure download and deletion controls. |

## Delivery order
1. Stabilize the current chat flow, message errors, draft/search behavior and PWA cache.
2. Add edit/delete/forward and robust unread state with additive migrations.
3. Add folders, archive/mute, media gallery, file sharing and polls.
4. Add privacy, block/report, sessions and rate limits.
5. Add scheduled/disappearing messages, groups, calls and backup/export.

## Current implementation in this pass
- Added conversation search over messages currently rendered in the open chat.
- Added per-account, per-conversation local drafts. Drafts are restored when the chat is reopened and cleared after a successful send.
- Bumped the service-worker shell cache so deployed clients can fetch the updated interface.

## Important boundaries
This project currently uses Supabase Auth, Postgres, Realtime and Storage. New features that change shared state must be backed by database constraints, RLS policies or carefully scoped RPCs. Client-only UI is not a security boundary.
