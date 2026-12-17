Full details: [docs/sync-server.md, Connect the app](https://github.com/Hazzatur/Dosis/blob/main/docs/sync-server.md#connect-the-app)

# Connect a device

Sync is optional and off by default. It shares your medicines and logged doses between your devices through a
[Dosis sync server](https://github.com/Hazzatur/Dosis/blob/main/docs/sync-server.md) that you (or someone you trust)
run. Whoever runs the server can read the data on it: it is not end-to-end encrypted. **One account is one
household**: every device of it sees and changes every person's data. In the app, connecting starts at
Settings → Data → Connect…. Release builds accept only `https://` addresses with a certificate from a public
authority.

## A new code from the server (recommended)

Whoever runs the server makes a token for each device with `gen-token`. With `--qr` and the server's address it
also draws a QR code in the terminal: see [Connect with a QR code](https://github.com/Hazzatur/Dosis/blob/main/docs/sync-server.md#connect-with-a-qr-code).
On Android, tap **Scan QR code**, then **Next**: the app checks the server and asks you to confirm. Clear the
terminal afterwards. A device with its own token can be removed without touching the others.

## Paste or type a code

A connect code is the address, `#`, then the token. Tap **Paste connect code**, or paste it into either field. On a
computer you can also type the address and the token into their own fields. Nothing is sent to the server until you
tap **Next**.

## Show connect code (from a device that's already connected)

On a connected device, **Show connect code** shows this device's code as a QR code and as text (address and token),
so you can set up another device of yours. On Android it asks for your screen lock first, if the phone has one.

- **It shares this device's token. Whoever has the code has full access**: they can read and change all the health
  data on your server, from anywhere the server can be reached. Show it only where no one else can see your screen.
- **Hiding the code doesn't cancel it.** The new device keeps working with the same token.
- **Removing that token on the server disconnects both devices.** Then give each one its own new token.
- It closes by itself after 2 minutes or when you leave Dosis. On Android it can't be screenshotted, and it is never
  copied to the clipboard. On a computer, screenshots, screen sharing and remote-desktop apps can capture it.
- Both devices share one rate limit, so right after connecting you may briefly see "The server asked to wait a bit".

Each device chooses whether it rings or only keeps track (Reminders on this device). A copied or restored phone
turns sync off until you connect it again.
