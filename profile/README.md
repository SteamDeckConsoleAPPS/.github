<div align="center">

<img src="https://avatars.githubusercontent.com/u/363940872?s=240&amp;v=4" width="112" alt="Steam Deck Console Apps logo" />

# Steam Deck Console Apps

### Steam Machine, Steam Deck and other Linux handheld gaming console apps.

**TV interfaces · Music and video · Couch-friendly Linux**

[Ελληνικά](https://github.com/SteamDeckConsoleAPPS/.github/blob/main/profile/README.el.md) · [Repositories](https://github.com/SteamDeckConsoleAPPS?tab=repositories) · [Netflix](https://github.com/SteamDeckConsoleAPPS/Netflix-TV-Linux) · [Spotify](https://github.com/SteamDeckConsoleAPPS/Spotify-TV-Linux) · [Disney+](https://github.com/SteamDeckConsoleAPPS/DisneyPlus-TV-Linux)

</div>

Independent Linux apps bringing original television interfaces to gaming handhelds, living-room PCs and desktops. Browse with a controller, watch films and live television, or listen to music through each provider’s normal account and content services. Each project has its own Linux host, documentation, screenshots and validation status.

## Working apps

| App | Current working state | Download |
| :--- | :--- | :--- |
| **[Netflix TV](https://github.com/SteamDeckConsoleAPPS/Netflix-TV-Linux)** | TV interface, profiles, films and episodes; playback tested on Steam Deck. | [AppImage preview.2](https://github.com/SteamDeckConsoleAPPS/Netflix-TV-Linux/releases/tag/v0.1.0-preview.2) | <!-- app:netflix -->
| **[Spotify TV](https://github.com/SteamDeckConsoleAPPS/Spotify-TV-Linux)** | Original VIDAA television interface and music integration. | [AppImage previews](https://github.com/SteamDeckConsoleAPPS/Spotify-TV-Linux/releases) | <!-- app:spotify -->
| **[Disney+ TV](https://github.com/SteamDeckConsoleAPPS/DisneyPlus-TV-Linux)** | Sign-in, profiles, catalogue and video; up to 720p measured. | [AppImage preview.2](https://github.com/SteamDeckConsoleAPPS/DisneyPlus-TV-Linux/releases/tag/v0.1.0-preview.2) | <!-- app:disney -->
| **[ERTFLIX TV](https://github.com/SteamDeckConsoleAPPS/ERTFLIX-TV-Linux)** | Films and episodes with picture and sound; 1080p measured on Linux. | [AppImage preview.2](https://github.com/SteamDeckConsoleAPPS/ERTFLIX-TV-Linux/releases/tag/v0.1.0-preview.2) | <!-- app:ertflix -->
| **[MagentaTV / COSMOTE TV](https://github.com/SteamDeckConsoleAPPS/MagentaTV-TV-Linux)** | QR linking, profiles, catalogue and live television in the working local integration. | [AppImage preview.1](https://github.com/SteamDeckConsoleAPPS/MagentaTV-TV-Linux/releases/tag/v0.1.0-preview.1) | <!-- app:magenta -->
| **[YouTube TV](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux)** | Guest browsing, Search and public-video playback on Linux. | [AppImage preview.1](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/releases/tag/v0.1.0-preview.1) | <!-- app:youtube -->
| **[Twitch TV](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux)** | Original guest television interface and live catalogue; device testing ongoing. | [AppImage preview.1](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/releases/tag/v0.1.0-preview.1) | <!-- app:twitch -->
| **[ANT1+ TV](https://github.com/SteamDeckConsoleAPPS/ANT1Plus-TV-Linux)** | Normal QR linking and picture/sound; 1080p measured on Linux. | [AppImage preview](https://github.com/SteamDeckConsoleAPPS/ANT1Plus-TV-Linux/releases) | <!-- app:ant1 -->

“Working” describes the current project state, with test coverage documented in each repository. Results vary by title, account, playback format and device. Netflix has a successful earlier physical Steam Deck playback test. Each newly packaged build, including Netflix preview.2, still needs its own handheld playback validation. **Netflix 4K is not achieved; HEVC/UHD, macOS and Android remain experimental tracks.** MagentaTV’s published preview predates the latest local QR fix; check the app’s README before testing that build.

## New TV app prototypes

These public repositories document the next applications being brought to Linux. Their verified milestones are narrower than a complete streaming player; none has a published AppImage yet.

| Project | Verified on Linux | Still to validate |
| :--- | :--- | :--- |
| **[SPORTFM TV](https://github.com/SteamDeckConsoleAPPS/SPORTFM-TV-Linux)** | Genuine TV interface and current catalogue; a user confirmed free-content playback without signing in. | Account linking, subscription/protected content, measured quality and Steam Deck packaging. |
| **[EON TV](https://github.com/SteamDeckConsoleAPPS/EON-TV-Linux)** | Original TV frontend reaches service-provider selection. | Sign-in, catalogue and playback. This remains a separate target from the new Nova TV app. |
| **[Nova TV](https://github.com/SteamDeckConsoleAPPS/NovaTV-Linux)** | The **new Nova TV Smart TV app** reaches its genuine Greek QR/device-activation screen. | Completed activation, catalogue and playback. Temporary activation codes are kept out of public screenshots. |
| **[Apple Music](https://github.com/SteamDeckConsoleAPPS/AppleMusic-TV-Linux)** | Normal Apple Account sign-in, library access and song audio are **user-confirmed** in the official-web Linux mode. | Original Luna TV interface, AppImage packaging and physical Steam Deck validation remain incomplete. |

**Apple Music has two separate tracks.** The working mode loads the official [music.apple.com](https://music.apple.com/) application in a CastLabs-based Linux host; it is not the original Luna television interface. The original TV track currently reaches only bootstrap, splash and drawing/composition initialization. No AppImage is published yet, physical Steam Deck playback is unverified, and playback quality or lossless audio has not been measured.

The repositories contain the owned Linux hosts, tests and research summaries. Their original provider packages, private application resources and account state are not included. Portable setup remains work in progress.

## In development — playback not working

| Project | Current boundary |
| :--- | :--- |
| **[Vodafone TV](https://github.com/SteamDeckConsoleAPPS/VodafoneTV-TV-Linux)** | UI and sign-in work have progressed, but video remains blocked. Private research repository. |
| **[Apple TV](https://github.com/SteamDeckConsoleAPPS/AppleTV-TV-Linux)** | Original splash and partial Welcome. Complete sign-in, catalogue and playback are not working. |

These two projects are not presented as ready-to-use streaming players.

## Decky Loader — two independent plugins

| Plugin | Purpose | Current checkpoint |
| :--- | :--- | :--- |
| **[Console Apps Store](https://github.com/SteamDeckConsoleAPPS/Console-Apps-Store-Decky)** | Browse the app catalogue, download reviewed AppImage releases, verify size/checksum and launch managed apps from Decky’s Quick Access menu. | **0.1.0-alpha.1 · source available.** Local build and automated installer checks pass. |
| **[Console Music](https://github.com/SteamDeckConsoleAPPS/Console-Music-Decky)** | Independently install or open Spotify TV, with an optional experimental **Music** entry in Steam’s left main menu. | **0.1.0-alpha.1 · source available.** Local build and automated checks pass. |

Store and Music have separate plugin identities, ZIPs, routes, settings and updates. **Neither requires the other.** Music does not yet provide in-game now-playing controls, MPRIS or audio routing. Apple Music playback is currently available in its separate official-web Linux host; integration into the Music plugin is still pending.

Neither plugin has been validated in a physical Steam Deck Gaming Mode session or published in Decky’s plugin store. Build instructions produce development ZIPs; there is no published plugin release download to claim yet. The next checks cover controller focus, Gamescope launching and coexistence with other menu plugins.

Both plugins are GPL-3.0-or-later. Console Music’s optional main-menu integration credits Jesse Bofill’s DeckWebBrowser work in its [third-party notices](https://github.com/SteamDeckConsoleAPPS/Console-Music-Decky/blob/main/THIRD_PARTY_NOTICES.md).

## Inside the apps

Screenshots from the running Linux applications. Captions identify welcome screens, guest browsing and playback.

<table>
<tr><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/Netflix-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/Netflix-TV-Linux/main/docs/screenshots/tv-home-modern.jpg" width="480" alt="Netflix TV: Original TV Home — compatibility capture." /></a><br /><strong>Netflix TV</strong><br />Original TV Home — compatibility capture.</td><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/Spotify-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/Spotify-TV-Linux/main/docs/screenshots/spotify-tv-home-focused.png" width="480" alt="Spotify TV: Original TV Home and focus." /></a><br /><strong>Spotify TV</strong><br />Original TV Home and focus.</td></tr>
<tr><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/DisneyPlus-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/DisneyPlus-TV-Linux/main/docs/screenshots/disney-tv-playback.png" width="480" alt="Disney+ TV: Actual playback trial." /></a><br /><strong>Disney+ TV</strong><br />Actual playback trial.</td><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/ERTFLIX-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/ERTFLIX-TV-Linux/main/docs/screenshots/ertflix-tv-player.png" width="480" alt="ERTFLIX TV: Original player controls during playback." /></a><br /><strong>ERTFLIX TV</strong><br />Original player controls during playback.</td></tr>
<tr><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/MagentaTV-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/MagentaTV-TV-Linux/main/docs/screenshots/magenta-tv-welcome.png" width="480" alt="MagentaTV: Earlier original Welcome capture." /></a><br /><strong>MagentaTV</strong><br />Earlier original Welcome capture.</td><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/ANT1Plus-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/.github/main/profile/assets/ant1-tv-welcome.png" width="480" alt="ANT1+ TV: Original ANT1+ Welcome screen." /></a><br /><strong>ANT1+ TV</strong><br />Original ANT1+ Welcome screen.</td></tr>
<tr><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/main/docs/screenshots/youtube-tv-search.png" width="480" alt="YouTube TV: Original guest Search screen." /></a><br /><strong>YouTube TV</strong><br />Original guest Search screen.</td><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/main/docs/screenshots/twitch-tv-guest-home.png" width="480" alt="Twitch TV: Original guest Home and live catalogue." /></a><br /><strong>Twitch TV</strong><br />Original guest Home and live catalogue.</td></tr>
<tr><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/SPORTFM-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/SPORTFM-TV-Linux/main/docs/screenshots/sportfm-home.webp" width="480" alt="SPORTFM TV: Genuine TV Home on Linux; free-content playback separately user-confirmed." /></a><br /><strong>SPORTFM TV</strong><br />Genuine TV Home on Linux; free playback separately user-confirmed.</td><td width="50%"><a href="https://github.com/SteamDeckConsoleAPPS/EON-TV-Linux"><img src="https://raw.githubusercontent.com/SteamDeckConsoleAPPS/EON-TV-Linux/main/docs/screenshots/provider-selection.png" width="480" alt="EON TV: Original service-provider selection; sign-in and playback unverified." /></a><br /><strong>EON TV</strong><br />Original provider selection; sign-in and playback unverified.</td></tr>
</table>

## Start testing

1. Choose a working app and check its Releases for a published AppImage asset. Source-only prototypes and Decky development plugins have separate build instructions; they are not ready-to-download players.
2. Make the AppImage executable and launch it once in Desktop Mode. Sign in only through the provider’s normal interface.
3. Add it to Steam as a native Linux non-Steam game, **without Proton**. Follow that app’s input and fullscreen instructions.
4. When reporting an issue, include the version, distribution, GPU, Desktop/Gaming Mode, input method and a short error. Do not publish pairing codes, cookies, tokens, accounts or raw DRM diagnostics.

Steam Machine, Steam Deck and other Linux handhelds are our target platforms. Universal device compatibility is not yet established. Controller, touch, mouse, suspend/resume and docked behavior are validated per app and build.

## Roadmap

- Maintain self-contained AppImage releases, checksums and setup instructions across the working apps.
- Clean installations and repeatable tests on physical Steam Deck and other handhelds.
- Consistent navigation, accessibility, audio handling and suspend/resume coverage.
- Advance Nova TV activation, EON account access and Apple Music’s native runtime interfaces, with playback verified separately.
- Validate the two independent Decky plugins on hardware before publishing plugin releases.
- Resolve Vodafone TV playback blockers and Apple TV runtime gaps.

Status updated **4 December 2026**.

<sub>Independent community projects, unaffiliated with Valve or the service providers. Each repository documents licensing, credits, account requirements and validation limits. Trademarks and service content belong to their owners.</sub>
