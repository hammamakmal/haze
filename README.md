# Haze

English | [Bahasa Indonesia](README.id.md)

Haze turns the notch of your Mac into a small music player with lyrics, clipboard history and simple volume, brightness and battery notices. It is free. There are no ads, accounts or subscriptions.

**[Download Haze](https://github.com/hammamakmal/haze/releases/latest)** for macOS 26 or later.

> **Apple has not checked this app.** macOS shows a warning the first time. To open it, go to **System Settings → Privacy & Security** and click **Open Anyway**. See [all steps](#download-and-open-it).

![The Haze player in the notch](images/player.png)

## What it does

- **Music:** controls what is playing in Spotify, Apple Music, a browser or your own audio files, with cover, waveform and lyrics.
- **Clipboard:** keeps what you copy, on this Mac only, after you turn it on. It also has snippets and shortcuts.
- **Notices:** shows volume, brightness, charger and headphone changes.
- **Lock Screen player (experimental):** shows the player, lyrics and widgets while your Mac is locked. It is off until you turn it on.
- **English and Indonesian**, in Settings → General → Language.

![Clipboard history in the notch](images/clipboard.png)

## What you need

- macOS 26 or later.
- A Mac with an Apple chip or an Intel processor. Haze has only been tested on one Apple silicon MacBook Pro with macOS 27.3. Intel Macs cannot go beyond macOS 26. Both the Intel part and macOS 26 are included but untested.
- A notch is not required. Other displays get a compact panel at the top.

## Download and open it

1. Download **Haze-0.6.1.dmg** from [Releases](https://github.com/hammamakmal/haze/releases/latest).
2. Open it and drag **Haze** to **Applications**.
3. Open Haze from Applications. macOS says it could not verify Haze. Click **Done**, not Move to Trash.
4. Open **System Settings → Privacy & Security**, scroll down to the message about Haze and click **Open Anyway**.
5. Confirm with your password or Touch ID, then click **Open**.

You need steps 3 to 5 once for each version you download.

**Why the warning?** Apple checks apps only for developers who pay for its yearly program. Haze is not in it, so Apple has not checked this app. Open it only if you trust where you got it. You never need to turn Gatekeeper off or run a command in Terminal. If macOS says that Haze contains malware or is damaged, do not open it, delete it and download it again from this page.

To check that your download is the original, run `shasum -a 256 ~/Downloads/Haze-0.6.1.dmg` in Terminal. The result for version 0.6.1 must be:

```text
ac772cd0ec0646a45a1c85c264c573b57507ad76f52353edba6bc27ac9d1622e
```

## Permissions

Haze works without any of these. macOS asks only when you use the feature.

| Permission | What for |
| --- | --- |
| Accessibility | Pasting a clipboard item into the app you are using. Without it, Haze copies and you press ⌘V. |
| Paste from Other Apps | Reading what you copy, after you turn on Clipboard |
| Automation | Controlling Spotify, Music or a player in your browser, if you choose that |
| System audio recording | Moving the waveform with the real sound, if you turn on Follow App Audio. Sound is never saved or sent. |
| Focus | The Focus widget on the Lock Screen |
| Files | Saving new screenshots in Clipboard, if you turn that on |

After an update, macOS can treat Haze as a new app because it has no Apple developer signature. Then you may need to give permissions again. If a switch is on but does nothing, remove Haze from that list in Privacy & Security and add it again.

## Privacy

Haze has no server, analytics or tracking. If you turn on lyrics search, song titles and artists go to lrclib.net. See [PRIVACY.md](PRIVACY.md) for everything that leaves your Mac.

## Lock Screen and private Apple interfaces

Haze uses parts of macOS that Apple does not document or support for other apps: **SkyLight** to show the player above the Lock Screen, **MediaRemote** to see what is playing, and **DisplayServices** to read the brightness. A macOS update can break them at any time.

- Haze cannot unlock your Mac. It does not read your password.
- While the Lock Screen player is on, anyone near your locked Mac can see the song and widgets and control playback.
- It is off for new users. Turn it off again in Settings → Lock Screen.
- If Haze stops during its first attempt, the feature turns itself off.

## Known limits

- Updates are not automatic. Check [Releases](https://github.com/hammamakmal/haze/releases) for a new version.
- Lyrics are not available for every song, and can belong to another version of it.
- The Spotify app does not let Haze choose Repeat One.
- The clipboard history file has no encryption of its own. Only your Mac account can open it. Add sensitive apps to the excluded list.
- Only one copy of Haze can be open at a time.

## Remove Haze

1. In Settings → General, turn off **Open at Login**. In Settings → Clipboard, you can clear the history.
2. Right-click the open notch and choose **Quit Haze**.
3. Move Haze from Applications to the Trash.
4. To delete its data too, choose **Go → Go to Folder** in Finder and delete these if they exist:
   - `~/Library/Application Support/local.haze.notch` (clipboard history and snippets)
   - `~/Library/Preferences/local.haze.notch.plist` (settings)
   - `~/Library/Caches/local.haze.notch`
5. Remove Haze from the lists in System Settings → Privacy & Security.

## Questions and problems

Open an [issue](https://github.com/hammamakmal/haze/issues). Issues are public, so leave out private details such as clipboard contents.

## License

Haze is free to use. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Haze is not connected to Apple, Spotify, Google, LRCLIB or Musixmatch. Their names belong to them.
