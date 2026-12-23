# User guide

[Download](https://github.com/NetworkNinja666/smart-route-manager/releases/latest) · [Overview](../README.md)

## Installation

Extract the release ZIP and move the complete app into `/Applications`. Run that copy, rather than a copy in Downloads or inside the project. During manual upgrades, quit older instances and replace the entire app bundle.

The app runs in the menu bar. Closing its window keeps monitoring active. To exit and clean up its routes, choose **Quit** (*Afsluiten*) from the menu bar menu. Enable **Launch at login** (*Start bij aanmelden*) in Settings if desired.

## Authorization and the helper

Open **Settings** (*Instellingen*) and click **Authorize route management…** (*Routebeheer autoriseren…*). Administrator authorization may be required. Wait while the button says **Starting helper…** (*Helper wordt gestart…*).

The app waits for the helper and retries temporary registration failures. If macOS consistently reports that Background Items approval is required, the app opens **System Settings → General → Login Items & Extensions**. Enable Smart Route Manager there; monitoring continues automatically as the helper becomes available. Do not repeatedly click Authorize while startup is still in progress.

After an update, an authorization prompt appears in the app's own Settings page. Choose **Authorize…** (*Autoriseren…*) to refresh the helper, or **Later** to postpone.

### Why use a privileged helper?

Changing system routes requires administrator privileges. The helper performs that limited work while the main interface runs as your normal user. Signed, authenticated IPC limits which app can send it requests. It selects and validates the gateway itself, records ownership and restoration data, and cleans up managed routes when the client disconnects or the active Mac user changes.

This keeps the entire GUI from running as root, supports multiple accounts on the same Mac, and preserves recovery information across crashes. Helper registration and startup can take time; the GUI must distinguish that from an actual approval request.

## Interface language

From version 1.0.12, Smart Route Manager follows the preferred language selected by macOS for the app. Supported languages are English, Dutch, French, German, Spanish and Italian. A per-app language preference in macOS is honored where available. English is the fallback when none of the preferred languages is available. Relaunch the app after changing its language, as with other native macOS apps.

The privileged helper uses the requesting user's app language for route messages. The language preference does not change gateway selection, destinations, route ownership or authorization. Names you entered for destinations remain your own text and are not translated.

## Destinations and DNS

Add a domain name, an HTTP(S) URL or an IPv4 address. A URL is normalized to its hostname; paths are removed. A new configuration starts with GitHub as its example destination. Existing saved lists are retained during updates.

Enabled domain names are resolved at least once a minute while monitoring runs. A shorter configured interval is honored; values longer than a minute are capped for DNS refresh. macOS controls upstream DNS caching and split-DNS selection.

New addresses receive routes through the physical gateway. Addresses no longer returned are removed from the desired set; a shared address stays routed while another enabled destination still uses it. Temporary DNS failures preserve the last valid addresses and are retried. Unchanged routes are verified without being rewritten.

**Check now** (*Nu controleren*) forces a DNS refresh. **Pause** (*Pauzeren*) releases managed routes and suspends normal DNS monitoring; **Resume** (*Hervatten*) restores monitoring.

## Existing routes and VPNs

Only an exact `/32` host route can conflict. A broader VPN or administrator network route remains in place while the app adds a more specific host route.

The override option is off by default. If enabled, eligible unscoped static host routes may be temporarily changed, with their original gateway recorded and restored during cleanup. The app does not delete unrelated external routes. Local, system and scoped routes remain protected.

Routes use the current physical gateway and interface. A real gateway/interface change triggers migration; a DHCP metadata renewal by itself does not. After adding a route, the helper checks the effective lookup with `route -n get`.

## Updates

Use **Check for updates…** (*Zoek naar updates…*) in Settings or the menu bar menu. Automatic checks run hourly while the app is running and can be disabled. Installation requires your consent.

The update feed and release archives are signed. Signing private keys are not stored in this repository. This development-signed test build is not Apple-notarized.

## Troubleshooting

- **No Dock icon:** expected. Use the menu bar icon to open the app or Settings.
- **Helper still starting:** allow the current authorization action to finish. Since 1.0.11, temporary registration errors are retried without requiring a second click. If it still fails, collect diagnostics; a successful compile alone does not establish that authorization works on every Mac.
- **System Settings opens but no change is available:** return to the app and check its helper status. A generic registration error should not open that page in 1.0.11. If the issue persists, include the installed version and helper status in a report.
- **Route conflict:** check for another running app copy or another active user's route ownership. Do not delete unknown system routes. Enable temporary overrides only if you intend to change an eligible existing static host route.
- **No physical gateway:** check Wi-Fi/Ethernet connectivity. Multiple physical uplinks can be ambiguous, and VPN interfaces are not selected as the physical gateway.
- **A website still uses the VPN:** confirm its actual IPv4 destinations. Websites can use additional domains, shared addresses or IPv6 beyond the configured hostname.
- **Diagnostics:** open **Activity** (*Activiteit*) → **Export diagnostics…** (*Exporteer diagnostiek…*). Review the file before sharing because it contains gateway, interface and destination information.

Quit uses bounded cleanup so a stalled helper does not indefinitely block logout or shutdown. Only managed routes are removed; saved overridden routes are restored where their current state still permits safe restoration.
