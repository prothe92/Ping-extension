# Ping-extension

**Status: empty.** This repository has no code yet — just this README.

Name suggests a browser extension that pings something (a server, a page, a service). To make it
real, the minimum is:

```
manifest.json      # Manifest V3, name + permissions
popup.html         # the UI behind the toolbar button
popup.js           # send the request, show the result
```

A minimal `manifest.json`:

```json
{
  "manifest_version": 3,
  "name": "Ping",
  "version": "1.0",
  "action": { "default_popup": "popup.html" },
  "permissions": ["activeTab"]
}
```

Load it with `chrome://extensions` → Developer mode → Load unpacked.
