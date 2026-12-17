Full details: [PRIVACY.md](https://github.com/Hazzatur/Dosis/blob/main/PRIVACY.md) and [SECURITY.md](https://github.com/Hazzatur/Dosis/blob/main/SECURITY.md)

# Privacy and security

## In short

- **No ads, no analytics, no tracking, no crash reporting.** No account: you don't sign in.
- **Your data stays on your device** unless you set up sync with a server that you run yourself. The developers of
  Dosis never receive your data and run no sync service.
- On Android the data is in the app's private storage and is left out of Google cloud backup.

## Things to know

- **Exported files are not encrypted**: backups, CSV files, automatic daily backups and doctor reports. Anyone who
  can open the file can read it. Keep them somewhere safe and delete old ones.
- **Sync is not end-to-end encrypted.** Whoever runs the server can read the data on it. One account is one
  household, with no per-person permissions.
- **A connect code is the key to your data on the server**, whether it is printed by the server or shown with Show
  connect code. Scan or show it only for your own devices. See [Connect a device](Connect-a-device).
- **Lock screen, widget and watches.** Reminders and the widget can hide medicine names, but each person's label is
  always shown, so pick a label you're comfortable showing there. A paired watch may show medicine names anyway.
- **App lock** (off by default) uses Android's own fingerprint, face or screen lock; reminders keep working while it is
  locked. The Linux and web apps have no app lock: don't use them on a shared computer account or browser profile.
- **Web**: whoever hosts the web app can change it to read your data, so host it yourself.

## Report a problem

- Security problems: privately, as described in [SECURITY.md](https://github.com/Hazzatur/Dosis/blob/main/SECURITY.md).
  Never in a public issue.
- Never post real health data anywhere: no real medicines, doses, notes, people's names, server addresses or tokens.

The licenses of Dosis and the projects it uses are in the app: Settings → About → Open-source licenses.
