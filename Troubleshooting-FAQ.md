Full details: [README](https://github.com/Hazzatur/Dosis#readme) and [docs/sync-server.md](https://github.com/Hazzatur/Dosis/blob/main/docs/sync-server.md)

# Troubleshooting and FAQ

**A reminder didn't ring.** Open Settings → "Will reminders ring?": it lists every check with a fix for each, plus
tips for your phone. You can also run the setup wizard again from Settings, then the 10-second test with the phone
locked. In Alarm style the sound plays on the **alarm volume**, not the notification or call volume. On Xiaomi,
Redmi and POCO phones, Autostart and the lock-screen and background pop-ups must be allowed. The Linux app rings only
while the computer is on and you're logged in, and the web app only while a Dosis tab is open: keep your phone as
your alarm.

**It rang twice, or there are two Dosis apps.** Two builds of Dosis are installed (for example a debug or self-built
one and a release). Both ring. Keep one: see [Switching builds](Install#android).

**Will my watch show reminders?** Dosis has no watch app yet. On Wear OS, phone notifications usually appear on the
watch too. In Alarm style (the default) the phone rings itself and posts the reminder notification silently, so the
watch usually shows it without vibrating. In Notification style the watch is alerted like the phone. Neither has been
tested on a real watch, so don't rely on a watch alone. A paired watch may show medicine names even when your lock
screen hides them.

**The widget looks out of date.** Android decides when widgets redraw. The widget is a glance, not a reminder:
reminders don't depend on it, and Today in the app is always current. Its Take button re-checks the data when you
tap it and is hidden while the app lock is on.

**"The server refused this device's token."** The token was removed or changed on the server. Get a new code and
connect again ([Connect a device](Connect-a-device)). **"…didn't accept this token"** while connecting: check that you
copied all of it. **"…doesn't trust the server's certificate"**: the server needs a certificate from a public
authority such as Let's Encrypt; a self-signed one doesn't work.

**"The server asked to wait a bit"** right after connecting a device with Show connect code: both devices share one
token and its rate limit. Dosis tries again by itself.

**Can Dosis tell me what to take?** No. Dosis can't give medical advice. Ask your doctor or pharmacist.

**Still stuck?** Open an [issue](https://github.com/Hazzatur/Dosis/issues) with made-up data only. Puedes escribir
en español.
