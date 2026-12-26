# Lounge for Crunchyroll

Explore Crunchyroll from the couch on a Windows PC. Browse categories with the orange focus bar, move through a five-column poster grid and preview a series before opening its episodes.

**[Download for Windows x64](https://github.com/CizzleGH/lounge-for-crunchyroll/releases/latest/download/Lounge-for-Crunchyroll-Windows-x64.exe)** &nbsp; · &nbsp; [Release notes](https://github.com/CizzleGH/lounge-for-crunchyroll/releases/latest)

Save the single EXE in a folder you can write to and run it. No ZIP, installer or separate artwork folder is needed. The binary is unsigned.

Windows 10 or 11, x64, with [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and an internet connection.

## Browse

Choose a category on the left and move right into the five-column poster grid.

![Lounge for Crunchyroll — Browse](docs/c-browse.jpg)

## Series preview

Check the synopsis and season count, then open Episodes & details on Crunchyroll.

![Lounge for Crunchyroll — Series preview](docs/c-details.jpg)

Screenshots show the signed-out app. Titles and availability vary by region and date. The images omit the bottom notices for readability.

## TV player

Crunchyroll has an orange timeline and centered playback buttons. From Play, move up and then right to the settings gear.

- **A / Cross** reveals hidden controls. Press again on Play or Pause to toggle playback.
- **B / Circle** cancels a seek or closes a panel. Hide the controls before backing out of the video.
- **LB / RB** or **L1 / R1** previews a ten-second jump. Hold to repeat. Press **A** to commit or **B** to cancel. Left and right also seek when the timeline has focus or the controls are hidden.
- **Settings** includes mute and restart for on-demand video. Audio and subtitle options, Skip Intro and Next Episode depend on the controls exposed by the service.

Scrubbing pauses playback and shows up to five thumbnails spaced ten seconds apart. The highlighted thumbnail represents the current ten-second interval. The timeline shows the exact destination. Press **LB / RB** or **L1 / R1** to start, then use left and right. Press **A / Cross** to jump or **B / Circle** to cancel. You can also drag the timeline.

When the service supplies no usable preview images, Lounge temporarily seeks the paused player to show one preview where seeking is available. Cancelling restores the original position locally. The service may record these temporary seeks in watch progress.

The overlay activates on compatible watch pages. Use **View / F10 → Use standard website** for the service’s own interface.

![Lounge for Crunchyroll player with a sample clip](docs/player.jpg)

This is the running app with a local test clip, example episode labels and a simulated Next Episode prompt. Image credit goes to [NASA / Bill Anders, Apollo 8](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/). The controls draw on [Crunchyroll’s player controls](https://help.crunchyroll.com/hc/article_attachments/22934571540756) and [settings](https://help.crunchyroll.com/hc/article_attachments/22934571538836).

## Controls

| Controller | Keyboard | Action |
|---|---|---|
| D-pad or left stick | Arrow keys | Move focus |
| A / Cross | Enter | Select |
| B / Circle | Esc | Go back or close a panel |
| Y / Triangle | / | Search |
| View / Create | F10 | Open Lounge settings |
| Menu / Options | F11 | Toggle full screen |

Use **Menu → Account** to reach Crunchyroll sign-in. First-run privacy and terms prompts belong to Crunchyroll. Use a mouse if a prompt needs it. You can use a keyboard and mouse for account forms.

Open **Lounge** to change hardware acceleration (restart required), switch to the standard website or open Edge. If a page changes and the TV layout is unavailable, the app can still display the service’s website.

## Account and playback

This is an independent app. Crunchyroll handles sign-in, subscriptions and playback on its own pages. Lounge has no login server and grants no free access to paid content. You need your own account and any subscription required for what you watch. The app uses a dedicated local WebView2 profile in `%LOCALAPPDATA%\LoungeForCrunchyroll`. Sign out on shared PCs.

Tested on signed-out pages with simulated controller input. Signed-in screens, protected playback and physical controllers have not been verified. If playback is unavailable, use **Open in Microsoft Edge** in the Lounge menu. You may need to sign in again in Edge.

## Automatic updates

The release EXE checks this repository for a newer stable release at startup. It verifies the expected asset URL, size and GitHub SHA-256 digest before replacing the EXE. Restart to run the new version. Keep the app in a writable NTFS folder. Set the environment variable `LOUNGE_DISABLE_UPDATES=1` before launch to opt out.

If a connection drops or GitHub is still preparing a release, leave Lounge open. It retries temporary failures twice in the background, normally after 4 and 15 seconds. GitHub may request a longer wait. If the update still fails, Lounge checks again the next time you launch it.

To troubleshoot an update, open `%LOCALAPPDATA%\LoungeForCrunchyroll` in File Explorer. The last two checks are recorded locally in `update.log` and `update.previous.log`. An installed update takes effect when you reopen Lounge.

## Build from source

Install stable Rust for Windows MSVC, the Visual Studio C++ build tools and a Windows SDK. Run PowerShell in this folder.

```powershell
.\Build.ps1
cargo test --locked --all-features
```

The output is `dist/Lounge-for-Crunchyroll-Windows-x64.exe`. Local builds leave automatic updates off by default. Use `.\Build.ps1 -GitHubUpdates` to follow this repository’s releases. Forks should change the repository and asset constants in `src/updates.rs` first.

## Console references

The orange focus bar, poster grid and series preview draw on Crunchyroll’s screenshots for [Xbox](https://www.crunchyroll.com/news/latest/2023/2/16/crunchyroll-launches-new-xbox-app-for-improved-user-experience) and [PlayStation 4](https://www.crunchyroll.com/news/latest/2022/8/11/crunchyrolls-new-ps4-app-makes-it-even-easier-to-customize-your-experience). This Windows interface is unofficial and is not affiliated with or endorsed by Crunchyroll. Artwork and trademarks belong to their respective owners.
