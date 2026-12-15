# apogee-notifications

Notifications for [Apogee](https://github.com/venomous-maker), as Laravel's: one
message to a user (or anyone) over the channels it chooses.

- **Channels:** mail (a `MailMessage` in the mail theme, or a whole mailable),
  database (an in-app inbox), broadcast (to the browser), log, and your own.
- **Queued per channel:** one job per notifiable and channel, each on its own
  queue, connection and delay, optionally only after the transaction commits.
- **Events:** `NotificationSending` (a listener can stop a channel),
  `NotificationSent` (with what the channel answered) and `NotificationFailed`.
- **Locale:** each notification is written in its own language, the
  notifiable's, or the app's.
- **Stores:** in memory, in a cache (Redis shares it between workers), or in a
  table. The memory and cache stores are capped per notifiable, so a
  long-running server doesn't grow.
- **A fake for tests,** with Laravel's assertions.

In an Apogee app the framework sets all this up: `user.notify(x)` works as is.

```typescript
import "std"
import "apogee-framework"

class InvoicePaid extends Notification {
    public amount: long = 0
    constructor(amount: long = 0) { self.amount = amount }
    fn via(_n: Notifiable) -> Array<string> { return ["mail", "database", "broadcast"] }
    fn toMail(_n: Notifiable) -> MailMessage {
        return new MailMessage().subject("Payment received").greeting("Hi!").line("We got ${self.amount} KES.")
            .action("View receipt", "https://x.io/r").line("Thanks for your business.")
    }
    fn toArray(_n: Notifiable) -> HashMap<string, any> { return {"amount": self.amount} }
}

user.notify(new InvoicePaid(500))
user.notify(new InvoicePaid(500).onQueue("notifications"))
Notifications.sendAll(admins, new InvoicePaid(500))
Notifications.route("mail", "ops@example.com").notify(new InvoicePaid(500))   // someone who isn't a user
user.notifications().unread()                                                // the database inbox
```

## Who can be notified

Anything that implements `Notifiable`:

- `routeNotificationFor(channel)` says where each channel sends: an address
  for `mail`, a channel name for `broadcast` ("" for the default), whatever
  your own channels need.
- `notifiableKey()` says who it is ("User:7").

It then has `notify(x)`, `notifyNow(x, channels)` and `notifications()`. A
notifiable that also implements `HasLocalePreference` gets its notifications
in its `preferredLocale()`.

## Notifications

A notification extends `Notification` and overrides what it needs:

| Method | What it does |
|---|---|
| `via(n)` | the channels (default: `["mail"]`) |
| `toMail(n)` | a `MailMessage`: subject, greeting, lines, an action button, salutation; `from`, `replyTo`, `cc`, `bcc`, `attach`, `tag`, `metadata`, `mailer(name)` |
| `toMailable(n)` | a whole `Mailable` instead (sent to the notifiable when it names no one) |
| `toDatabase(n)` | what the inbox keeps (default: `toArray(n)`) |
| `toBroadcast(n)` | a `BroadcastMessage` for the browser (default: `toArray(n)`) |
| `toArray(n)` | the data, for the channels above and the log |
| `databaseType()`, `broadcastType()` | the type stored or sent (default: the class name) |
| `shouldSend(n, channel)` | false skips that channel (checked on the worker too) |
| `failed(e)` | a queued one ran out of tries |

## Channels

| Channel | What it does | `NotificationSent.response` |
|---|---|---|
| `mail` | sends the mail through the sender's mailer (or the one `MailMessage.mailer(name)` names) | the `SentMessage` |
| `database` | keeps it in the sender's `store` | the `StoredNotification` |
| `broadcast` | `Broadcast.send` to `routeNotificationFor("broadcast")`, else `private-<key>` (`private-User.7`), as `BroadcastNotificationCreated` with the data, `id` and `type` | the channel name |
| `log` | a line per notification | the line |
| your own | `extend(name, fn(n, x))`, or `extendChannel(name, channel)` with a class that implements `NotificationChannel` | what its `send` returns |

The response is `any` because each channel answers with its own type.

## Sending

```typescript
let notifications = Notifications.sender()          // or the container's NotificationSender
notifications.send(user, x)                          // queued when x asks and there is a queue
notifications.sendAll([ada, bob], x)
notifications.sendNow(user, x, ["database"])         // now, over just these channels
```

Each notifiable's copy gets its own id unless the notification sets one.

**On the queue:** `onQueue(name)`, `onConnection(name)` and `delay(seconds)`
queue a notification. It goes as one job per notifiable and channel, so a
channel that fails is retried alone. Per channel, `viaQueues()`,
`viaConnections()` and `withDelay(n)` override them:

```typescript
class Digest extends Notification {
    fn via(_n: Notifiable) -> Array<string> { return ["mail", "database"] }
    fn viaQueues() -> HashMap<string, string> { return {"mail": "mail", "database": "fast"} }
    fn withDelay(_n: Notifiable) -> HashMap<string, long> { return {"mail": 300 as long} }
}
```

`afterCommit()` queues it only once the database transaction it was sent in
commits, and not at all if that rolls back. `tries` and `backoff` set the
job's attempts (default 3, then 10 s and 60 s).

**Events** (when the sender has `events`): `NotificationSending` before each
channel (`stop()` skips it), `NotificationSent` after, and `NotificationFailed`
when a channel throws. The exception goes on, so a queued job is retried.

## The inbox

The database channel keeps notifications in a `NotificationStore`:

| Store | Where | Notes |
|---|---|---|
| `MemoryNotificationStore(limit)` | this process | the newest `limit` (200) per notifiable |
| `CacheNotificationStore(cacheStore, prefix, ttl)` | a grav-cache store | Redis shares it between workers; `limit` per notifiable; `ttl` expires them |
| `DatabaseNotificationStore(pool, table)` | a table | run `CreateNotificationsTable` as a migration (or `createTable()`) |

`notifications.inbox(user)` (or `user.notifications()`) is a
`NotificationInbox`: `all()`, `unread()`, `read()`, `unreadCount()`,
`find(id)`, `markAsRead()` (all), `markOneAsRead(id)`, `markOneAsUnread(id)`,
`delete(id)` and `clear()`. The per-id methods only touch that notifiable's
own notifications. The stores also have `prune(seconds)` for read
notifications older than that (`CacheNotificationStore` prunes one notifiable
with `pruneFor`, and expires the rest with `ttl`).

In an app, `notifications.store` in the config chooses `memory` (the default),
`cache` (the app's cache store) or `database`; `notifications.limit` and
`notifications.cache_ttl` set the cap and expiry.

## Testing

```typescript
let f = Notifications.fake()
user.notify(new InvoicePaid(3))
f.assertSentTo::<InvoicePaid>(user, fn(x: InvoicePaid) -> bool { return x.amount == 3 })
f.assertSentToVia::<InvoicePaid>(user, "mail")
f.assertSentToTimes::<InvoicePaid>(user, 1)
f.assertNotSentTo::<InvoicePaid>(other)
f.assertNothingSentTo(other)
f.assertSentOnDemand::<InvoicePaid>("mail", "ops@example.com")
f.assertSentTimes::<InvoicePaid>(1)
f.assertCount(1)
f.assertNothingSent()
```

The fake records the channels each notification would go over, after
`shouldSend`.

## Speed and memory

Measured on one core with the database and log channels:

- Memory store: about 220,000 sends a second, flat as it fills. At its cap
  (1,000 users × 200) it holds steady at 155,000 a second with constant RSS
  over 1M sends.
- Cache store (in-memory cache): about 180,000 a second, with constant RSS at
  the cap. It is lighter than the memory store, because it keeps JSON text.

apogee-mail 0.3.3's sender fell from 147,000 to 14,000 a second by 50,000
notifications, and grew without bound.

## Tests

```
grav test tests/notifications.grav
```
