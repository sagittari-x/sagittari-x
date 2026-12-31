<p align="center">
  <img src="assets/banner.svg" alt="Sagittarix. Private apps for adults. Dark glass, neon, no cloud." width="100%">
</p>

I build apps for Windows and Android, mostly in Flutter. I like dark interfaces with a bit of neon, and software that keeps your data on your own devices.

### Sagittarix

The main project here: a private ecosystem of apps for adults. Every app installs on its own, but they share one look and one local database.

> [!WARNING]
> Sagittarix is 18+. Its repositories are private and the installers are not published.

<p align="center">
  <img src="assets/puppy.svg" width="296" alt="sagitt.puppy: tasks, streaks and training with XP, trophies and a shop. Windows, Android.">
  <img src="assets/kitty.svg" width="296" alt="sagitt.kitty: the same engine for women, with content of its own. Windows, Android.">
  <img src="assets/dom.svg" width="296" alt="Sagitt.Dom: the partner's remote, paired over the local network. Android, Windows.">
  <img src="assets/widgets.svg" width="296" alt="SagittWidgets: live modules that snap to the Windows desktop grid.">
  <img src="assets/browser.svg" width="296" alt="SagittBrowser: a booru client with folders, followed tags and sync. Windows, Android, web.">
  <img src="assets/velvet.svg" width="296" alt="Sagitt.Velvet: discreet encounters, for now a mockup on demo data. Web, Android.">
</p>

### Under the hood

- **One core.** Theme, database, sync and reminders live in a shared `sagittarix_core` package, so a change there reaches every app.
- **No cloud.** Devices sync directly over the local network, encrypted with AES-GCM.
- **One look.** Dark glass and a neon accent you pick yourself: violet, hot pink, cyan, lime or amber.

<p align="center"><code>Flutter</code> · <code>Dart</code> · <code>SQLite</code> · <code>Windows</code> · <code>Android</code></p>
