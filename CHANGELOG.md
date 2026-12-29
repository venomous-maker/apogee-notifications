# Changelog

Every release of apogee-notifications, newest first. Each is a `vX.Y.Z` tag
with a GitHub release carrying its section; the `grav` line in `grav.toml` says
which compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

Needs grav 1.24.0 or later.

- The channels of `sendNow` can be written out: `sendNow(user, x, "mail", "database")`,
  and so can those of `route(...).notifyNow(x, ...)`. An array still works.
- Queueing a notification encodes each job once, not twice (only `afterCommit()` needs
  the early copy).

## 0.2.0 (2026-12-18)

### Security

- **Breaking:** the text of a notification's mail (`line()`, `greeting()`, `salutation()`,
  `action()`) is shown as it is, not read as Markdown, HTML or template tags; use
  `markdown()` for Markdown of your own (apogee-mail 0.5.0).
- Uses grav-db 0.4.1 and grav-orbit 0.4.0.

## 0.1.1 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4, apogee-lang 0.2.4, apogee-broadcast 0.2.4.

## 0.1.0 (2026-12-15)

The first release: notifications move here from apogee-mail (0.3.3), with
Laravel's feature set.

- Moved from apogee-mail: `Notification`, `Notifiable`, `AnonymousNotifiable`,
  `NotificationSender`, the stores, `NotificationSent`, `NotificationFailed`,
  `NotificationMail` and `SendQueuedNotification`. `MailMessage` stays in
  apogee-mail.
- Queued per channel: a job per notifiable and channel; `viaQueues()`,
  `viaConnections()`, `withDelay(n)`, `onConnection()`, `afterCommit()`, `tries`,
  `backoff`, and `failed(e)` when a queued one runs out of tries.
- Events carry the notifiable and the notification. `NotificationSending`
  (stoppable) is new; `NotificationSent` has the channel's response.
- The broadcast channel, with `toBroadcast()`, `BroadcastMessage` and
  `broadcastType()`.
- Mail: `toMailable(n)` sends a whole mailable. `MailMessage` (apogee-mail) has
  `from`, `replyTo`, `bcc`, `mailer`, `tag` and `metadata`.
- Locale: `locale(name)`, `HasLocalePreference`, and the sender's `locale`.
- `sendNow(n, x, channels)`, `sendAll`, `route(...).notify(x)`,
  `NotificationChannel` classes (`extendChannel`).
- `user.notify(x)`, `notifyNow` and `notifications()` (a `NotificationInbox`),
  and the `Notifications` facade.
- Stores: `find`, `markAsUnread`, `readFor`, `deleteFor` and `prune`;
  `CacheNotificationStore` over any grav-cache store; `MemoryNotificationStore`
  indexed and capped per notifiable (it was one list scanned and grown without
  end); `CreateNotificationsTable`.
- The fake: `assertSentToVia`, `assertSentToTimes`, `assertNothingSentTo`,
  `assertSentOnDemand`, `assertSentTimes` and `sent()`.
- Each notifiable's copy has its own id, unless the notification sets one.
- Needs grav 1.18.1: the notifiable is typed `Notifiable` on events and queued
  jobs, which reflection can fill from that release on.
