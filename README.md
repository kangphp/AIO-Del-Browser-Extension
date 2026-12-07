# AIO Del Browser Extension

A student productivity project exploring browser extension workflows, campus announcement notifications and user-initiated session assistance for the Del campus information system.

> Development prototype. Use only with authorized accounts and in accordance with campus system policies. Do not enter real credentials until the privacy and security review is complete.

## Architecture

```mermaid
flowchart LR
  P[Popup UI] --> B[Background service worker]
  P --> S[(Extension local storage)]
  B --> S
  A[Browser alarms] --> B
  B --> C[Authorized campus service]
  B --> N[Browser notifications]
```

The Manifest V3 configuration registers a background service worker and popup. The source also includes a separate diagnostic content script; it is not registered as a manifest content script.

| File | Responsibility |
| --- | --- |
| [manifest.json](manifest.json) | Browser permissions and entry points |
| [popup.html](popup.html), [popup.js](popup.js) | Settings and user interface |
| [background.js](background.js) | Background scheduling, storage and notification logic |
| [content.js](content.js) | Diagnostic page parsing |
| [css/style.css](css/style.css) | UI styling |

## Local inspection and demo

1. Clone the repository.
2. Review the manifest permissions, storage and logging code before loading the extension.
3. In a disposable Chromium browser profile, open the extension management page, enable developer mode and load the repository directory as an unpacked extension.
4. Inspect the popup and background service worker using browser developer tools. Keep any demonstration offline or use a controlled mock environment; do not connect to a real campus account during portfolio review.
5. Remove the extension and clear its local data after the demonstration.

The repository uses Chrome extension APIs; Firefox compatibility is not verified.

## Portfolio presentation

Demonstrate the popup/settings UI, explain event-driven background processing and notification flow, and describe how permissions and local data should be minimized. Use mock announcements and synthetic screenshots instead of real student information.

## Privacy and readiness

Credential handling and diagnostic logging require hardening before real-world use. Review permission minimization, data retention, error handling and background scheduling. No claim of secure credential storage, production readiness or official campus endorsement is made.

Static review covered the manifest, popup script, background script and diagnostic content script. Browser compatibility, runtime behavior and live integration were not tested.

## License

See [LICENSE](LICENSE).
