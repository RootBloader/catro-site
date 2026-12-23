---
title: Support
description: Help with the Catro video player.
permalink: /support
---

# Catro support

Need help? Email [catroapp@icloud.com](mailto:catroapp@icloud.com). See also the [privacy policy](privacy).

Catro needs iOS, iPadOS, macOS or tvOS 26.6 or later. Support covers the latest version of the app, so update before you report a problem.

Catro is a player for videos you already have. It doesn’t include any movies or shows.

## Choose a library

On iPhone and iPad, tap **Local** at the top of **Settings** to open Account. On Mac, open **Settings → Account**. Choose **Jellyfin** or **Sphynx** to sign in. On iPhone, iPad and Mac, **Add Server** in Local Videos takes you to Account.

- **Local files** on iPhone, iPad and Mac uses **Add Folder** to find videos in a folder and its subfolders. Add the folder again to pick up new files. If a video moves or access expires, choose **Remove from List** and add its folder again. This leaves your original intact.
- **Jellyfin** connects to your existing server. Enter its address and use your username and password, or choose **Quick Connect** and approve the code in a signed-in Jellyfin app. This mode plays the original video directly. If a file won’t play, check account permissions and try a compatible version.
- **Sphynx Server** pairs with a server address and six-digit profile PIN. Ask the person who runs your server for both. On Apple TV, you can also choose **Sign in with iPhone**.

Once signed in, tap the service name in Settings to manage your account on iPhone and iPad. To switch services, choose **Sign Out** in Account, then choose the other service. Signing out removes the current account’s downloads from this device.

## Change your Sphynx PIN

On iPhone or iPad, tap **Sphynx** in Settings. On Mac, open **Settings → Account**. Choose **Change PIN**, enter your current PIN, then enter and confirm a new six-digit PIN. If it’s already in use, choose another. This device stays signed in. Use your new PIN to sign in again on other devices, including Apple TV.

If you forgot your PIN, ask the server administrator to reset it under **People**.

## Downloads and history

On iPhone, iPad and Mac, both servers support downloads for eligible titles. Check available storage and download permissions. For season downloads, Sphynx lets you review availability by episode. Jellyfin queues files directly. Find saved copies on the **Downloads** shelf on Home.

Use **Remove from Continue Watching** to hide a title and keep your resume position. Jellyfin hides it on this device. Sphynx syncs the change across your profile.

On Sphynx only, **Settings → Account → Reset Watch History & Preferences** permanently clears this profile’s viewing history, watchlist and pending alerts across devices and restores default alert preferences. Your PIN, photo, sign-in and downloads stay. This action is also available on Apple TV.

## Troubleshooting

If your server is unreachable, verify its address, network connection and Local Network permission in system settings. Enter the full port if your server uses a custom one. Without a port, Sphynx tries HTTPS on 941, then 8787 for local servers, then 443. Jellyfin tries HTTPS on 443 and 8920. For local addresses without a scheme, Jellyfin can also try HTTP on 8096. Use an explicit HTTPS address to require encryption. Only use HTTP on a trusted network.

If your session expires, open **Settings → Account** and sign in with the same server and profile to recover saved progress and downloads. To switch accounts, choose **Sign Out**. This removes the account’s local library, downloads and unsynced progress.

If progress is missing, check the selected library, account and server connection. Local videos don’t sync progress to a server. To turn off skip lookups for Sphynx, disable **Show Skip Buttons** in Video settings.

## Contact support

Email [catroapp@icloud.com](mailto:catroapp@icloud.com) with your app version, device model, OS version, library type, error message and the steps that cause the problem. Catro is published by Thomas Finnell.

I can help with the app. For a forgotten PIN, a missing title or a server that is down, ask the person who runs your server.

Redact private details from screenshots. Never send a password, PIN, token or playback URL.
