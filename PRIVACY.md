# Privacy

English | [Bahasa Indonesia](PRIVACY.id.md)

Haze has no server, account, analytics, advertising or crash reporting. The developer receives nothing from your Mac.

## What leaves your Mac

| Where | What | When |
| --- | --- | --- |
| lrclib.net | Title and artist of the song, and the name and version of Haze. For a video, this can be a title and artist taken from its name. | Only if you choose Turn On for lyrics in the introduction, turn on Search LRCLIB Automatically, or click Search LRCLIB |
| i.scdn.co (Spotify) | A request for the cover of the current song | Only if you choose Spotify as the source in Haze |

Like every website, these services can see your IP address. LRCLIB and Spotify handle that under their own rules. Haze stores no cookies and no cache for these requests.

If you turn on Web Player Controls, Haze uses the YouTube Music or Spotify tab that is already open in your browser. It reads the song, the buttons and visible lyrics there, and presses a button when you click it in Haze. It checks tab addresses to find those two sites and does not keep or send them.

## What stays on your Mac

- **Clipboard history and snippets**, only after you turn on Clipboard. They are in `~/Library/Application Support/local.haze.notch/Clipboard`. Only your Mac account can open them, but the file has no encryption of its own. Copies that apps mark as confidential are skipped by default. A damaged history file is kept beside the new one, and Clear History does not delete it.
- **Settings**, in `~/Library/Preferences/local.haze.notch.plist`. They include songs you saved as favorites in Haze and lyrics timing you changed, by title and artist.
- **Audio** for the waveform is handled in memory and never saved or sent.
- **Text in copied images** is recognized on your Mac.

To delete everything, follow "Remove Haze" in the [README](README.md).

Questions? Open an [issue](https://github.com/hammamakmal/haze/issues). Issues are public.
