# Milen

A light bar for Windows 11, with the colors of your wallpaper or one of nineteen themes, and 112 widgets. In English, Spanish, French, German, Russian and Brazilian Portuguese. Only the downloads are here.

## Download

**[Milen-Setup.exe](https://github.com/Kaiz-2/Milen-LK/releases/latest/download/Milen-Setup.exe)**, for 64-bit Windows 11.

1. Open it. The first time, Windows will warn you that it does not know the program: choose "More info" and "Run anyway".
2. Choose your language.
3. Follow the steps: the bar, the theme or the colors, and where and when. A preview shows how it will look.

It installs just for your user and asks for no administrator rights.

## Update

Milen checks every few hours whether there is a new version. If there is, it tells you, and downloads nothing until you click "Update". Your settings and tasks stay as they are. You can turn this off in the settings.

## Uninstall

In Milen's Settings > General, or in Windows Settings > Apps > Installed apps. The Windows taskbar comes back by itself.

**If something goes wrong,** `Ctrl+Alt+Shift+F12` closes Milen and brings the Windows taskbar back.

## Privacy

Milen collects nothing about you. It connects to check whether there is a new version and to download it. The rest only happens if you turn it on or add it:

- **Weather**, in Settings > Privacy: the place that you choose is sent to [Open-Meteo](https://open-meteo.com).
- **Lyrics**, in Settings > Privacy: the title, the artist and the length of what plays are sent to [LRCLIB](https://lrclib.net).
- **Calendars and accounts**, in Settings > Accounts: Milen talks straight to each service, only to read. Your keys and links are kept on your PC, encrypted with your Windows account.
- **Codes from Gmail**, off until you turn it on: Milen reads your recent mail straight from Google, only to find verification codes. It cannot change, delete or send anything.
- **Discord calls**, only if you connect Discord: Milen talks to the Discord on your PC, and to discord.com for the permission and to renew it. It changes your microphone and sound, or hangs up, only when you press its buttons.
- **Ideas and bugs**, in Settings: only when you press Send, what you wrote and a line of data that you see first go to a private mailbox of the author, kept with Google and Discord. It needs no account, and says who you are only if you write it.
- **Widgets that show something from outside**, such as coins, currencies or headlines, ask the service named in their panel while they are on your bar or their panel is open. Your public address is only asked for when you press its button.
- **The Claude Code and Codex widgets** count usage from the files of those programs on your PC. They only keep figures, and send nothing.

Your notifications are only read if you allow it, and are neither saved nor sent.

## Third-party licenses

Milen includes the fonts [Figtree](https://github.com/erikdkennedy/figtree) and, for Russian, [Onest](https://github.com/google/fonts/tree/main/ofl/onest) (SIL Open Font License 1.1), and the libraries [windows-rs](https://github.com/microsoft/windows-rs) and [serde_json](https://github.com/serde-rs/json) (MIT or Apache 2.0).
