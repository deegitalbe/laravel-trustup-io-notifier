---
"@deegitalbe/laravel-trustup-io-notifier": patch
---

Calls to notifier give up after 3 s to connect and 10 s in total, so a network outage no longer holds the app's workers for 30 s per call.
