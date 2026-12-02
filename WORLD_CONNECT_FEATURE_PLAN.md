# World Connect — Feature implementation plan

Last audited: 2026-12-02

## Current implementation audit

This repository currently contains a single-page web app wrapped with Capacitor Android.

Working or partially working in the current browser code:
- Firebase email/password registration and sign-in.
- Firestore user and public-profile documents.
- Prefix search of public profiles.
- One-to-one text chat UI with Firestore message writes and realtime reads.
- Client-side 24-hour message expiry filtering (expired messages are hidden from the query).
- Local camera preview, photo capture, basic CSS/canvas filters, and local video recording.
- Local story preview, emoji/sticker tray, and voice recording preview.

Not yet implemented as real multi-user services:
- Friend requests, accepted-friend lists, and friend management.
- Audio/video calls. The current startCall() only displays an alert; no WebRTC signalling or media connection exists.
- Cloud delivery of photos, videos, voice messages, stickers, documents, or stories. Current attachment/story/voice previews are local to the device.
- Persistent shared stories and a global video feed.
- A real privacy/settings screen, block list, report workflow, account deletion, and user-controlled discoverability.
- Guaranteed physical deletion of expired messages. Firestore rules can hide expired messages, but a scheduled cleanup/TTL policy is required to remove stored documents.
- A verified Android release build pipeline/artifact.

## Required implementation sequence

### 1. Backend foundation and security
- Enable Firebase Authentication providers intentionally; retain email/password until other providers are configured.
- Configure Firestore indexes required by profile search and message expiry queries.
- Add Firestore collections and rules for friendRequests, friendships, blocks, reports, calls, stories, and media metadata.
- Keep private account data separate from public discovery profiles. Never expose email addresses in public profiles.
- Validate all writes (sender, participants, payload type, timestamps, size limits) in security rules and server-side code where appropriate.
- Configure Firebase Storage rules for authenticated uploads, per-user ownership, file size/type limits, and access limited to conversation participants or approved story visibility.
- Configure Firestore TTL or a scheduled trusted cleanup function for 24-hour message deletion; client-side filtering alone is not deletion.

### 2. Friends and messaging
- Add friend request states: pending, accepted, declined, cancelled.
- Allow chat initiation only according to the product's chosen policy (friends-only or open messaging with request inbox).
- Add message types: text, sticker, image, video, audio, document.
- Store uploaded media in Firebase Storage; store only metadata and download references in Firestore.
- Add delivery/read receipts, pagination, retry/error states, and abuse limits.
- Keep 24-hour expiry based on server timestamps and enforce it in rules/queries.

### 3. Audio and video calls
- Use WebRTC for peer media.
- Use Firestore (or a dedicated signalling service) for authenticated offer/answer/ICE signalling and call state.
- Add a TURN relay service for reliable connectivity across mobile networks/NATs. STUN-only calling is not reliable enough for production.
- Add incoming-call screen, accept/decline, ringing timeout, busy state, mute, speaker, camera switch, hang-up, and call cleanup.
- Do not ship hard-coded TURN credentials; use short-lived credentials from a trusted backend.
- Test on two physical Android devices on different networks.

### 4. Camera, filters, media and stories
- Preserve the current local camera studio as a starting point.
- Add selfie/back-camera switching, flash where supported, timer, aspect ratio, front-camera mirror control, and capture permissions.
- Add filter preview and export consistency for both photos and videos; current CSS/canvas filters are basic effects, not face-tracking/beauty filters.
- Upload selected media to Storage and publish metadata only after upload succeeds.
- Add story audience controls, expiry, reporting, and deletion.
- Add video feed playback, upload progress, compression/transcoding strategy, and content moderation/reporting.

### 5. Privacy, safety and account settings
- Add profile visibility controls and searchable-by-name toggle.
- Add block/unblock; blocked users must not be able to search, message, call, or view restricted stories.
- Add report reasons and a private moderation queue; never expose reporter identity to the reported user.
- Add who-can-message/call/story settings, online/last-seen controls, and read-receipt controls.
- Add session sign-out and account deletion workflow with data-retention disclosure.
- Add notification preferences and permission explanations.

### 6. Release and quality checks
- Add a reproducible Capacitor Android build workflow and upload APK/AAB artifacts.
- Run syntax checks and test the hosted web app before packaging.
- Test registration, two-account search, friend request, messaging, expired messages, uploads, permissions, calls, block/report, and app restart on two physical Android devices.
- Do not label a feature "live" until the two-device test passes.

## Important release blockers

- Production calling requires a configured signalling path and TURN service.
- Media sharing requires Firebase Storage SDK integration and Storage rules.
- Physical message deletion requires TTL or a trusted scheduled cleanup.
- A UI control or local preview is not evidence of a working multi-user feature.
- Never publish a build as fully functional until the above acceptance tests pass.


## Product reference review (2026-12-02)

Reviewed public product information for Snapchat and WhatsApp. World Connect should implement equivalent user needs with its own visual identity and original code; it must not copy proprietary assets, branding, or private implementation details.

### Snapchat-inspired experience
- Camera-first creation flow with photo/video capture, front/back camera switch, creative filters, stickers, text, and effects.
- Friends-first chat with photo/video snaps, voice notes, and audio/video calling.
- Stories with friend audience controls, expiry, and a separate public discovery feed.
- Optional location sharing only after explicit opt-in; default is off.
- Profile and friendship management, including remove, block, and report.

### WhatsApp-inspired communication
- Reliable one-to-one and group text messaging.
- Photo, video, document, sticker, and voice-message attachments.
- Delivery/read state, message reply/forward/delete, and user-selected disappearing-message timers.
- Voice/video calls with incoming-call notifications and group-call state.
- Status updates with audience selection and 24-hour expiry.
- Privacy controls for profile photo, about, last seen/online, read receipts, group invitations, and blocked accounts.

### World Connect navigation target
1. **Home** — people discovery, friend requests, suggested creators.
2. **Chats** — conversation list, search, unread count, message requests.
3. **Camera/Create** — camera opens quickly; capture, filters, stickers, text, gallery.
4. **Stories** — friends' stories, own story, audience selector, expiry.
5. **Profile** — profile edit, privacy, blocked users, account and help settings.

### Implementation order and release gates
- P0: Authentication reliability, private/public data separation, Firestore rules, abuse reporting and block enforcement.
- P1: Real friend requests and conversation list; two-device text chat, delivery/read receipts, and 24-hour expiry.
- P2: Firebase Storage media upload/download for photos, videos, documents, and voice notes; story publishing and expiry.
- P3: WebRTC audio/video calling with authenticated signalling, TURN relay, incoming-call notifications, and two-network device tests.
- P4: Native-quality beauty effects/face tracking, camera effects catalogue, group chat/calls, optional location/map, and creator discovery.
- Release gate: no item is marked live until it passes tests with two separate user accounts on two physical devices. Never advertise local-only previews as sent or published content.
