<p align="center">
  <img src="docs/assets/banner.svg" alt="TrayTunnel: a tray icon in the Windows taskbar that turns green when the VPN is connected" width="720">
</p>

<h1 align="center">TrayTunnel</h1>

<p align="center">
  <b>Your Cisco VPN, one click away.</b><br>
  A tiny Windows tray icon that connects your existing Cisco Secure Client or AnyConnect VPN for you.<br>
  No password typing, no Cisco window, no admin rights.
</p>

<p align="center">
  <a href="https://savidini.de/TrayTunnel/">Website</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="https://github.com/savidini/TrayTunnel/releases/latest">Latest release</a>
</p>

---

## Install

Open **Windows PowerShell** as your normal user (not as administrator) and run:

```powershell
& ([scriptblock]::Create((irm 'https://savidini.de/TrayTunnel/manage.ps1'))) -Action Install
```

On first start, enter your VPN address, username and password once. After that, just click the dot.

| To… | Run the same command with |
| --- | --- |
| Install | `-Action Install` (optionally add `-DesktopShortcut` or `-NoLaunch`) |
| Update | `-Action Update` |
| Uninstall | `-Action Uninstall` |
| Pick from a menu | no `-Action` at all |

The manager downloads the latest GitHub release, checks its size, SHA-256 hash and version, and only then installs it into `%LOCALAPPDATA%\TrayTunnel`. Install, update and uninstall close a running tray first. None of them disconnect the VPN or touch Cisco software.

> [!IMPORTANT]
> **Don't run Cisco's own VPN window at the same time.** Cisco lets only one app control the VPN. Turn off autostart for the Cisco Secure Client UI (`csc_ui.exe`, or `vpnui.exe` on AnyConnect) and exit it from its tray icon. **Keep Cisco's VPN agent service (`csc_vpnagent` or `vpnagent`) running**, because TrayTunnel needs it.

## Use

| Icon | Meaning |
| :---: | --- |
| ⚪ Grey | Disconnected, cancelled, or VPN off on the company network |
| 🟠 Amber | Connecting, reconnecting, waiting for a network, or disconnecting |
| 🟢 Green | Connected |
| 🔴 Red | Connection failed or lost, or Cisco's state couldn't be read |

These are the default colours. You can change them in **Settings > Appearance**.

- **Left-click** to connect or disconnect. Click again while it's amber to cancel.
- **Right-click** for status, **Settings**, **Start with Windows** and **Exit**.

## How it works

```mermaid
flowchart LR
    A([You click the<br>tray icon]) --> B[TrayTunnel decrypts<br>your saved password]
    B -- "stdin: address,<br>username, password" --> C[Cisco vpncli.exe]
    C --> D[Cisco VPN<br>agent service]
    D --> E((VPN))
```

TrayTunnel doesn't replace your VPN. It types into Cisco's own command-line client, `vpncli.exe -s`, for you:

```text
connect vpn.example.com
alice
••••••••••
```

Your company's VPN profiles, policies, driver and agent stay fully in charge. Afterwards TrayTunnel asks Cisco for the state every few seconds. While connected, it keeps a hidden Cisco CLI listener registered, so status changes reach the icon right away.

**Your password** is stored encrypted with Windows DPAPI (`ConvertFrom-SecureString`), readable only by your Windows account. It exists in plain text only in memory while it's handed to Cisco, and never appears in process arguments, environment variables, temporary files, the registry or the log. This protects a copied settings file, but not against malware already running as you.

## Features

- 🏢 **Off at the office.** In Settings, turn on *Automatically disconnect VPN on the company network* and enter your company DNS suffix, for example `office.example.com`. Every five seconds TrayTunnel checks your physical Ethernet and Wi-Fi adapters. On an exact match it disconnects, shows grey, and keeps Connect disabled until you leave that network.
- 🔎 **Finds Cisco itself.** Detects Secure Client 5.x first, then legacy AnyConnect 4.x, including after an in-place Cisco upgrade.
- 👤 **Per-user, no admin.** Lives in your profile, refuses to run elevated, and never changes Cisco software.
- 🚀 **Starts with Windows.** Toggle it from the right-click menu.
- 📜 **One readable script.** Plain Windows PowerShell 5.1, no dependencies, MIT licensed.

## Requirements and limits

**Works with:** Windows 10 or 11, Windows PowerShell 5.1, Cisco Secure Client 5.x or AnyConnect 4.x with `vpncli.exe`, and a gateway that asks for address, username, then password. It may also wait successfully for a push approval on your phone, depending on the gateway.

**Not for:** browser sign-in (SAML, Microsoft Entra ID), separate or changing one-time passcodes, certificate pickers, untrusted-certificate prompts, group menus before login, or varying policy questions. A Cisco profile alias or a `host/group` address often keeps the prompts fixed. If your gateway shows a login banner, Settings can answer it with `y`.

## More

<details>
<summary><b>Upgrading from VPN CLI Tray or AnyConnect Tray</b></summary>

TrayTunnel replaces **VPN CLI Tray** (`VpnCliTray`) and **AnyConnect Tray** (`AnyConnectTray`). Run the normal install or update command. The installer closes a recognized old tray, copies and verifies your settings (including the encrypted password and company network rule), keeps your Start with Windows and Desktop shortcut choices, and removes the old scripts, startup entries, shortcuts and logs only after the new installation checks out. Unrelated files and invalid settings are left alone. You don't need to re-enter your password under the same Windows account.

Existing TrayTunnel settings win. If both old versions exist, valid VPN CLI Tray settings win over AnyConnect Tray settings. The old `https://savidini.de/VpnCliTray/manage.ps1` address forwards to the TrayTunnel manager.
</details>

<details>
<summary><b>Install from a source checkout</b></summary>

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install.ps1                   # install or update
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Uninstall.ps1                 # uninstall
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\TrayTunnel.ps1 -HealthCheck   # read-only check
```
</details>

<details>
<summary><b>Start it manually</b></summary>

Use the **TrayTunnel** Start Menu shortcut, or run:

```powershell
powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -WindowStyle Hidden -STA -File "$env:LOCALAPPDATA\TrayTunnel\TrayTunnel.ps1"
```

This hands off to a hidden PowerShell process right away, so no window stays open. Starting it twice doesn't create a second icon.
</details>

<details>
<summary><b>Exit and uninstall details</b></summary>

**Exit** closes the tray and its hidden Cisco listener. It doesn't disconnect an active VPN, delete settings, remove shortcuts or change Start with Windows. Cisco may show its own dialogs once the listener is gone.

**Uninstall** removes TrayTunnel's own startup entry, Start Menu and Desktop shortcuts, installed script, encrypted settings and log, plus recognized installations under the old names. It doesn't change or remove Cisco software.
</details>

---

<sub>TrayTunnel is not affiliated with, sponsored by, or endorsed by Cisco. Cisco, Cisco Secure Client and AnyConnect are trademarks of their respective owners. Licensed under the [MIT License](LICENSE).</sub>
