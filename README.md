# Smart Route Manager

Route selected IPv4 destinations through your Mac's physical Wi-Fi or Ethernet gateway, including while a VPN is connected.

**[Download the latest release](https://github.com/NetworkNinja666/smart-route-manager/releases/latest)** · [Installation and troubleshooting](docs/USER-GUIDE.md)

Requires **macOS 26 or later** and **Apple Silicon (M1 or later)**. This repository hosts app downloads, signed update feeds and documentation. Application source code is not currently published here.

## Features

- Manage domain names, URLs and explicit IPv4 addresses in one list.
- Automatically detect the physical network gateway and interface.
- Recheck DNS addresses at least once a minute and update routes when addresses change.
- Preserve unchanged routes and destinations still used by another entry.
- Keep the last valid routes during temporary DNS failures.
- Run entirely in the menu bar, with no Dock icon.
- Follow the macOS language preference in English, Dutch, French, German, Spanish or Italian, with English as the fallback language (from 1.0.12).
- Pause route management, view activity and export diagnostics.
- Remove managed routes on exit and restore temporarily overridden routes.
- Check automatically for signed updates through GitHub Releases, or use **Check for updates** manually.

## Screenshots

English documentation previews rendered from the app's SwiftUI interface using sample data, before authorization. They illustrate the controls; they do not demonstrate live routes. From 1.0.12, the app follows the language selected by macOS. English button names below are accompanied by their Dutch equivalents in the guide.

![Destinations, physical gateway and route status](docs/images/websites-en.png)

![Update preferences, network checks and helper authorization](docs/images/settings-en.png)

## Quick start

1. Download and extract the ZIP from [Releases](https://github.com/NetworkNinja666/smart-route-manager/releases/latest).
2. Move the complete **Smart Route Manager.app** into **Applications**. Quit old copies before replacing the app.
3. Open it from Applications. Find its icon in the menu bar and choose **Open settings** (*Open instellingen*).
4. Click **Authorize route management** (*Routebeheer autoriseren…*) and approve the macOS authorization request. If macOS actually requires Background Items approval, enable the app in **System Settings → General → Login Items & Extensions**.
5. Add your destinations and choose **Check now** (*Nu controleren*).

After an update, the app may ask you to authorize the refreshed helper. Version 1.0.11 retries temporary registration failures and waits for helper startup within the same action. System Settings is opened only for a confirmed approval requirement. See the [guide](docs/USER-GUIDE.md) if startup still fails.

## How routing works

Each resolved destination receives a specific IPv4 **/32 host route** through the detected physical gateway. A broader VPN route is not treated as a conflict. After adding a route, the helper verifies the gateway and interface with `route -n get` before reporting it active.

DNS answers are rechecked every minute while monitoring is running; shorter configured intervals are supported. Changed answers update the desired routes. Identical answers leave existing routes intact. DNS uses the macOS system resolver, including its DNS cache and split-DNS configuration.

The optional **Temporarily override existing static /32 host routes** setting is off by default. It can temporarily change an eligible existing static host route; the original is saved for restoration. System, local, scoped and ambiguous routes remain protected.

## Updates

The app checks for updates every hour while running, unless automatic checks are disabled. **Check for updates…** (*Zoek naar updates…*) is also available in Settings and the menu bar menu. You choose whether to download and install an update.

Releases and the update feed are digitally signed. Updates have been hosted on GitHub since version 1.0.7. Versions 1.0.2 and earlier need a manual installation to gain the updater.

## Scope and release status

This is a test release, signed with an Apple development certificate and not notarized by Apple. macOS may require additional confirmation before opening it.

Only IPv4 is supported. A route affects the entire destination IP address, including other services sharing that address. URL paths, IPv6 and additional domains used by a website are not individually covered. Destinations routed through the physical connection can bypass your VPN tunnel.

Do not post diagnostics publicly without reviewing them: reports include network and destination details.
