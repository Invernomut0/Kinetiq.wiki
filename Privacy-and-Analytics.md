# Privacy and Analytics

- Window captures used for effects stay **in memory** and are never written to disk or sent anywhere.
- The optional [[Screen Saver]] keeps one local desktop snapshot, deleted when you turn it off.
- Kinetiq uses public macOS APIs only.

## Optional analytics

Analytics are **off by default**. Kinetiq asks once; **Don't Share** is the default and only **Enable Analytics** turns them on. Change your mind any time in **Settings → Privacy & Analytics**.

When enabled, Kinetiq sends a small, fixed set of events (for example which feature page you opened, which effect played or was chosen, a quality change) with a pseudonymous installation ID and your Mac's configured country. It never sends window titles, screenshots, documents or app names. Advertising use is denied.

Full technical detail: [docs/telemetry.md](https://github.com/Invernomut0/Kinetiq/blob/main/docs/telemetry.md).
