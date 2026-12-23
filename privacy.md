---
title: Privacy policy
description: How Catro handles your information.
permalink: /privacy
---

# Privacy policy for Catro

**Effective December 22, 2026** · Published by Thomas Finnell · [catroapp@icloud.com](mailto:catroapp@icloud.com)

This policy covers the Catro app for iPhone, iPad, Mac and Apple TV. In it, “I” and “me” mean Thomas Finnell, Catro’s publisher.

## In short

- Catro has no ads or tracking. I don’t collect app analytics or sell data. Some services Catro connects to, including TheIntroDB, keep usage records as described below.
- Catro is a player, not a hosted service. It doesn’t send me your library, searches or viewing history.
- Catro connects to the files, addresses and media servers you choose. Those services, and the few listed below, receive what they need to work.
- I receive information only if you email me or if Apple shares test feedback or crash reports with me. The private demo servers I run for App Review also receive what reviewers send them.

## Who runs your server

Sphynx and Jellyfin are self-hosted. The server you sign in to is run by you or by someone you choose. That person controls its settings, connected services, logs and how long records are kept, and may be able to see your profile and viewing activity. Ask them about the information on their server. I don’t offer a server to Catro users. The only Catro servers I run are private demos for App Review.

## Local files and video addresses

On iPhone, iPad and Mac, you can open a video or choose a folder without signing in. Catro scans selected folders and subfolders for videos. It saves names and file references on this device and reads file details such as size and modification date to show you information about a video. Local search stays on the device. Catro does not send local file playback progress to Jellyfin or Sphynx. A cloud file provider may need to retrieve a file before it opens.

Choose **Remove from List** to forget a saved reference. The original file stays in its folder.

When you use **Play URL**, your device contacts the address you enter and may contact other hosts that serve parts of the stream. Those services receive your IP address and the requested address, including any access information in the link. Use addresses you trust and avoid sharing private playback links.

## Connecting to a server

Catro checks the server address you enter. When you sign in, it stores session credentials in the Apple Keychain. It caches library data and viewing progress on this device so it can display your library and sync updates when the server is available.

**Jellyfin.** Your chosen server receives sign-in details and an app-generated device identifier. Quick Connect lets you authorize this device from another signed-in Jellyfin app. The server receives searches, library and artwork requests, favorites, playback activity, watched status and requests for original video files. Some playback preferences, including language and subtitle choices, sync to your Jellyfin account and can affect other clients. Dismissing a Continue Watching card hides it on this device.

**Sphynx.** Pairing sends your profile PIN, device name and platform to your server over HTTPS. Changing your PIN sends the current and new PIN to that server. Your server receives searches, watchlist changes, availability checks, playback requests and progress updates.

Sphynx offers titles from the libraries its administrator connects, and looks up details and artwork on TMDB. The administrator can also install extensions, which can change how the server behaves, including which services it contacts and what it shares with them. Ask your administrator which extensions they use. When you play or download a video, Catro requests a link from Sphynx and your device connects directly to the host that serves the video.

**Profile photos.** On iPhone, iPad and Mac, choosing a profile photo sends a copy to your selected server. You can remove it in Account settings. Signing out leaves the server copy in place.

Use servers you trust and prefer HTTPS. Local Jellyfin connections can use HTTP, which leaves sign-in details and playback traffic unencrypted. Jellyfin playback links can contain a session token. Server and proxy operators should protect their logs and avoid recording private links.

## Artwork, skip buttons and trailers

- **Artwork.** Catro can load Sphynx artwork directly from TMDB’s image service. The device clears its browsing artwork cache on a 90-day cycle.
- **Skip buttons.** **Show Skip Buttons** is on by default. For eligible Sphynx videos, including downloaded videos, Catro asks TheIntroDB when you can skip parts of the video. Your device sends the numeric TMDB title ID, video duration and, for episodes, the season and episode numbers. These details can identify what you’re watching. TheIntroDB also receives your IP address. Catro keeps the timestamps in memory for the current app session and does not save them with downloads. To stop future lookups, turn off **Show Skip Buttons** in Video settings.
- **What TheIntroDB keeps.** [TheIntroDB’s privacy policy](https://theintrodb.org/docs/privacy) says it keeps IP addresses for up to 30 days to limit requests and detect abuse. It keeps usage and technical data, such as which API endpoints are called and how often, for up to 12 months for analytics and abuse prevention. It then deletes or anonymizes that data. The policy does not say how long it keeps individual title IDs.
- **Trailers.** Opening a YouTube trailer takes you to YouTube, which receives the video identifier and connection information.

Network services receive your IP address and request details. Their operators control their logs and retention.

## Downloads, notifications and connected devices

Downloads on iPhone, iPad and Mac save videos, metadata and artwork on this device. Jellyfin downloads request the original file from your server. For Sphynx downloads, Catro tries to refresh TMDB metadata and artwork about monthly while your server is reachable. It removes stale metadata and artwork after about five months without a refresh. The video stays until you delete it or sign out.

On iPhone and iPad, the system can show a download title and progress on the Lock Screen or Dynamic Island. If you enable Sphynx watchlist alerts, Catro checks your server for updates and schedules local notifications. Titles can appear on the Lock Screen. You can change alert settings in Catro or notification permissions in system settings.

## Apple features

These features are provided by Apple, whose [privacy policy](https://www.apple.com/legal/privacy/) covers its part.

- **SharePlay.** When you watch together, Catro shares the title, its artwork and identifier, the type of server, a scrambled code that identifies the server address, and playback position and status with the people in your session. It doesn’t share your sign-in details or video links. Each person plays the video from the server with their own account.
- **Search, Siri and Shortcuts.** On iPhone, iPad and Mac, Catro adds titles, descriptions and small posters from your server library to the search index on your device, so you can find and play them. Signing out removes them.
- **Handoff.** Catro can pass the page or video you have open, and your position, to your other Apple devices. You can turn off Handoff in system settings.
- **Top Shelf.** On Apple TV, the Home Screen can show titles you are watching and your progress. Anyone using the Apple TV may see them.
- **Sign in with iPhone.** To sign in to Sphynx on Apple TV, your iPhone or iPad can send the server address to the Apple TV and approve the request.
- **Now Playing and AirPlay.** System playback controls may show the title, artwork and position. AirPlay sends playback to the receiver you choose.

## Diagnostics

Playback statistics are off by default. If you turn them on, they appear on your device and are not sent to me.

Your device’s system log can contain technical details about playback, including video addresses. Catro doesn’t send me this log. Remove private links before you share a log or diagnostic report with anyone.

If you test Catro through TestFlight, Apple shares crash reports, basic device and usage information, and any feedback or screenshots you submit with me. If you use the App Store version, Apple shares crash and usage data with me only if you allow it in your device’s settings. I use this information to fix and improve Catro.

## Removing your data

- **Delete a download** to remove the saved copy from this device. The server’s original is unaffected.
- **Sign out** to cancel transfers and remove the account’s local session, downloads and cached library data. Unsynced progress may be lost. Catro requests revocation from the server. If it is unreachable, the remote session may remain valid. Ask your server administrator to review active sessions.
- **Session expiry** removes the expired credential. Catro keeps the account identity, cached library, downloads and queued progress for sign-in recovery.
- **Reset Watch History & Preferences** on Sphynx clears your profile’s history, watchlist, scheduled watches and alert preferences on the server. Your profile, photo and downloads remain. Signing out alone does not erase server history. Contact your server operator about deleting other server records.

## Children

Catro is not directed at children, and I don’t knowingly collect information from them. If you think a child has emailed me personal information, contact me and I’ll delete it.

## Support email and this website

If you email me, I receive your address and whatever you include. I use it to answer you and fix problems, and I don’t sell it or use it for marketing. My email is hosted by Apple’s iCloud Mail. I keep messages for as long as I find them useful for support, and I’ll delete yours if you ask.

The service that hosts this page may log your IP address and basic browser information.

## Your choices and rights

You can use Catro with local videos without an account. Depending on where you live, you may have the right to ask for a copy of your personal information, correct it or have it deleted. Email me about anything you have sent me. For information on a media server, contact the person who runs it.

## Changes

If this policy changes, I’ll update this page and its effective date.

## Contact

Thomas Finnell · [catroapp@icloud.com](mailto:catroapp@icloud.com)
