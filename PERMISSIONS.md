# Permissions and protection modes

This describes version 0.1.1. Permission declarations are not equivalent to grants: Android and the user control the relevant access. Sensitive access is requested for communication-management functions, not for advertising or remote collection.

| Access | Purpose |
| --- | --- |
| Default phone role / CALL_PHONE | Dialer, call UI, user-initiated calls and full call filtering |
| READ_CALL_LOG | Correlate actual missed-call records with private blocked-call records |
| READ_PHONE_STATE | SMS sending and subscription selection |
| READ_CONTACTS | Optional contact lookup and contact-based rules |
| POST_NOTIFICATIONS / USE_FULL_SCREEN_INTENT / VIBRATE | Allowed communication alerts and incoming call presentation |
| Default SMS role / READ_SMS / RECEIVE_SMS | Read SMS inbox, filter incoming messages, quarantine and recover messages |
| SEND_SMS | User-initiated text messaging |
| RECEIVE_MMS / RECEIVE_WAP_PUSH | Default SMS role compatibility and unsupported-MMS warning; not full MMS delivery |
| Call screening role | Experimental companion call filtering with another default dialer |
| Notification listener access | Experimental companion SMS filtering; access is broad, but matching is limited to eligible notifications from the current default SMS app |

The app has system-protected service and receiver entry points; their binding and broadcast permissions are guards, not blanket app grants. The current manifest has no Internet permission, no accessibility service and disables Android application backup.

## Full versus companion

| Channel | Full protection | Companion |
| --- | --- | --- |
| Calls | Uses default phone role, aims to silence and hide matched calls while leaving them unanswered by default | Requests silent ringing for eligible calls; another dialer may display call UI or missed alerts |
| SMS | Uses default SMS role, filters before app alerts, keeps quarantined text recoverable | Dismisses eligible new notifications after they are posted; not pre-alert blocking or message deletion |

Carrier ringback, voicemail, forwarding, wearables, manufacturer behavior and notification access can affect results. Hidden or unavailable callers are not generally available to companion screening. Companion SMS may not identify all senders, grouped messages or message transport (SMS/RCS). Full SMS does not support normal MMS or RCS; use a complete messaging app if those are important.

Google Play Protect can block internet-downloaded apps requesting sensitive permissions. The current candidate is affected. The developer has submitted a review request; this does not establish approval. Keep Play Protect enabled.

See [Privacy](PRIVACY.md) and [Installation](INSTALL.md).
