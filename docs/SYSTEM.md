# Installed app services

A protocol 1 SDK may include `system.info` in its ready features. A host that
supports it returns `system` alongside the initial context. A missing descriptor
means unknown support. The SDK then reports `version: 0` and no services.
Existing context fields are unchanged.

```json
{
  "version": 1,
  "services": {
    "storage.read": { "version": 1, "granted": true, "available": true },
    "surfaces.open": { "version": 1, "granted": true, "available": false }
  }
}
```

Entries describe the calling session only. A listed operation is supported.
`granted` means its capability is present in that session. `available`
means the view has the necessary host integration, independently of grants.
Check both. Unknown operations must be ignored. Reopening a frame starts new
negotiation. Every operation is still authorized at execution time. Discovery
does not approve an effect or expose a controller, account, file path or token.

A file explicitly selected in the app's own browser input can be decoded locally
by the SDK. It is never a host grant. No file chooser request travels over the
bridge. Cancelling has no effect. Accept a single UTF-8 text file up to 100000
bytes. Reject invalid UTF-8 and NUL bytes. Preview before changing the draft.
Storage writes still use the app's grant, schema and expected revision.
