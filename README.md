<p align="center">
  <img src="https://raw.githubusercontent.com/MikeWhileCoding/hacs_printbuddy/main/.github/readme/logo.png" alt="PrintBuddy Logo" width="300">
</p>

<h1 align="center">PrintBuddy – Home Assistant Integration</h1>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=MikeWhileCoding&repository=hacs_printbuddy&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Open your Home Assistant instance and open this repository in the Marketplace (formerly HACS)."></a>
</p>

<p align="center">
  <a href="https://github.com/hacs/integration"><img src="https://img.shields.io/badge/HACS-Custom-orange.svg" alt="HACS: Custom"></a>
  <a href="https://github.com/MikeWhileCoding/hacs_printbuddy/releases/latest"><img src="https://img.shields.io/github/v/release/MikeWhileCoding/hacs_printbuddy.svg?label=release&color=blue&display_name=release" alt="Latest release"></a>
  <a href="https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow" alt="License: MIT"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-2025.5%2B-41BDF5.svg" alt="Home Assistant 2025.5+"></a>
</p>

> [!WARNING]
> **Work in progress.** This is a fork of [Spegeli/hacs_bambuddy](https://github.com/Spegeli/hacs_bambuddy), the BamBuddy integration, being moved over to PrintBuddy. So far only the texts are: the code still installs as `bambuddy`, the logo and screenshots are still BamBuddy's, and it has not been tested against a PrintBuddy server. What is left: the [checklist](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/TODO.md).

A custom <a href="https://www.home-assistant.io/">Home Assistant</a> integration for **PrintBuddy**: the status, camera and controls of your Bambu Lab printers on your dashboard.

[PrintBuddy](https://github.com/vmhomelab/printbuddy) is a self-hosted dashboard for your 3D printer fleet, a fork of [BamBuddy](https://github.com/maziggy/bambuddy). The integration talks only to your own PrintBuddy server, through its REST API and its live connection; it uses no cloud.

*This is the integration, not the app: it connects Home Assistant to a PrintBuddy server — on any machine, or inside Home Assistant with the [PrintBuddy app](https://github.com/vmhomelab/printbuddy-ha-addon).*

📚 Everything in detail, for the latest release: the [documentation](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/README.md).

---

## ✨ Features

- **Printer status** — the print with its progress and times, temperatures, fans, HMS messages
- **AMS and spools** — every AMS unit as its own device; filament by vendor and profile, as in Bambu Studio; drying; PrintBuddy's spool inventory
- **Control** — pause, stop and skip objects; speed, temperatures, fans, the light, ventilation; the printer's own AI detection
- **Camera** — live view and snapshots through PrintBuddy
- **Dashboard card** — one card per printer, shipped with the integration, arranged as you like
- **Smart plugs** — switch them, see their power and energy, turn the printer off after a print
- **Maintenance and updates** — the printer's tasks, a connection check, new PrintBuddy and firmware versions
- **Local and live** — no cloud, any number of printers, and most changes show as soon as PrintBuddy hears of them

New to a word such as AMS, HMS or K profile? The [Glossary](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/glossary.md) explains it.

---

## 📸 Screenshots

*The dashboard card that comes with the integration, on simulated printers.*

<p>
  <img src="https://raw.githubusercontent.com/MikeWhileCoding/hacs_printbuddy/main/.github/readme/cards/status.png" alt="The Status tab: a running print with its cover and times, smart plugs, temperatures, AMS colors and fans" width="300">
  <img src="https://raw.githubusercontent.com/MikeWhileCoding/hacs_printbuddy/main/.github/readme/cards/two-nozzle.png" alt="The Status tab of a two-nozzle H2D Pro with four AMS and eight AMS HT units" width="300">
  <img src="https://raw.githubusercontent.com/MikeWhileCoding/hacs_printbuddy/main/.github/readme/cards/control.png" alt="The Control tab: heating, the print options and the jog pad" width="300">
  <img src="https://raw.githubusercontent.com/MikeWhileCoding/hacs_printbuddy/main/.github/readme/cards/filament.png" alt="The Filament tab: each slot's material, color and what is left, load and unload, drying" width="300">
</p>

---

## 📋 Requirements

- Home Assistant **2025.5** or newer
- A running [PrintBuddy](https://github.com/vmhomelab/printbuddy) server, built on BamBuddy **1.2.5.7** or newer (an H3C needs **1.3.1**), that Home Assistant can reach — with your printers added in PrintBuddy first (see [PrintBuddy's documentation](https://wiki.printbuddy.tech)): the integration shows what PrintBuddy manages
- A PrintBuddy API key with **Read Status**, **Control Printer** and **Manage Maintenance**; **Manage Inventory** is optional (see **Create an API key** under Configuration)
- For the controls: the printer's **developer LAN mode** on — without it the printer ignores the commands PrintBuddy passes on (see [Troubleshooting](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/troubleshooting.md#printers-and-controls))
- For the installation: the Marketplace (formerly HACS), part of Home Assistant from 2026.11 on, or [HACS](https://hacs.xyz) on an older one

---

## 🧩 Home Assistant App

The [PrintBuddy app](https://github.com/vmhomelab/printbuddy-ha-addon) runs PrintBuddy itself on Home Assistant OS, installed and updated like any other app. With the app, set up the integration with the address you open PrintBuddy with, such as `http://homeassistant.local:8000` (not `localhost`).

---

## 📦 Installation

You need a PrintBuddy API key for the setup: see **Create an API key** under Configuration. Already on PrintBuddy's page in the Marketplace? Choose **Install** there. Otherwise, follow the steps for your Home Assistant.

### Marketplace (formerly HACS)

[![Open your Home Assistant instance and open this repository in the Marketplace (formerly HACS).](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=MikeWhileCoding&repository=hacs_printbuddy&category=integration)

The badge opens PrintBuddy in your Marketplace. Without it:

1. In Home Assistant, open **Settings → Marketplace**.
2. Choose **Add from link**.
3. Enter the repository under **GitHub link**, as `MikeWhileCoding/hacs_printbuddy` or the full address:
   ```text
   https://github.com/MikeWhileCoding/hacs_printbuddy
   ```
4. Choose **Add**.
5. Open **PrintBuddy** on the **Browse** tab, under **New** or **Available**, or search for it. Choose **Install**, then **Install** in the dialog that warns "You install this at your own risk".

No restart needed: the setup opens by itself.

<details>
<summary>Home Assistant before 2026.11: HACS</summary>

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=MikeWhileCoding&repository=hacs_printbuddy&category=Integration)

The badge opens PrintBuddy in your HACS. Without it:

1. In Home Assistant, open **HACS**.
2. Select the three dots `⋮` in the top right corner and choose **Custom repositories**.
3. Paste the repository URL:
   ```text
   https://github.com/MikeWhileCoding/hacs_printbuddy
   ```
4. Select **Integration** as the **Type** and select **Add**.
5. Find **PrintBuddy** in the list and select **Download**.
6. Restart Home Assistant.

</details>

### Manual installation

1. Download the `Source code (zip)` of the latest release from the [Releases](https://github.com/MikeWhileCoding/hacs_printbuddy/releases) page.
2. Copy its `custom_components/bambuddy` folder to `/config/custom_components/bambuddy/`.
3. Restart Home Assistant.

### Updates and betas

New versions show under **Settings → Updates** and take a restart of Home Assistant. Betas and other versions: [Updating](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/updating.md).

---

## ⚙️ Configuration

### Create an API key

1. In PrintBuddy, open **Settings → API Keys** and choose **Create Key**.
2. Give it a name, such as `Home Assistant`, and tick the permissions listed after these steps.
3. Copy the key: PrintBuddy shows it only once.

**Required** — the integration refuses a key that lacks one:

- **Read Status**: everything Home Assistant shows, the camera included.
- **Control Printer**: the controls — print, speed, temperatures, fans, light, ventilation, moving the axes, filament, drying, HMS answers, the AI detection, the AMS filament backup, clearing the plate and switching smart plugs.
- **Manage Maintenance**: marking maintenance done.

**Optional:**

- **Manage Inventory**: assigning spools of PrintBuddy's inventory to a slot from Home Assistant; without it, the spool PrintBuddy assigned to a slot still shows.

PrintBuddy cannot add a permission to an existing key: if one is missing, create a new key and enter it in Home Assistant.

PrintBuddy enforces the permissions only while its authentication is on (**Settings → Authentication**). With it off, anyone who can reach PrintBuddy can control your printers, so turn it on before you create the key. The integration checks the key either way: see [PrintBuddy's authentication](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/configuration.md#printbuddys-authentication).

### Set up the integration

1. After an install from the Marketplace the setup is already open. Otherwise go to **Settings → Devices & services → Add integration** and search for **PrintBuddy**.
2. Enter PrintBuddy's address — the one you open it with in your browser, such as `192.168.1.20:8000` or `https://printbuddy.example.com` — and the API key. **Verify SSL certificate** only matters for an `https` address; turn it off for a self-signed certificate.
3. Choose your printers: all are selected. Each becomes a device named as in PrintBuddy, its AMS units devices of their own.
4. If Home Assistant offers **Name and assign**, choose **Skip and finish**, or pick areas first. The names come from PrintBuddy, and a name given in Home Assistant goes back: rename a printer in PrintBuddy.

Next: your printers are under **Settings → Devices & services → PrintBuddy**; add the [dashboard card](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/dashboard-card.md#add-the-card) to see and control them.

Adding and removing printers, another address or key, live updates: [Configuration](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/configuration.md).

---

## 🃏 Dashboard card

The integration brings its own card: one per printer, with its status, camera, temperatures, AMS colors and controls. Nothing else to install. Pictures of it are in the section **Screenshots**.

> [!NOTE]
> After installing or updating the integration, reload the browser page (twice if the card is still missing). In the companion app: **Settings → Companion app → Troubleshooting → Reset frontend cache**.

1. Open a dashboard, choose **Edit dashboard** (✏️), then **Add card**. On a dashboard Home Assistant fills automatically, it may first ask you to take control.
2. Switch to **By card**, search for **PrintBuddy** and choose **PrintBuddy printer**.
3. Check the printer: the editor starts with one already chosen. The other options can stay as they are.

Every tab, chip and option: [Dashboard card](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/dashboard-card.md).

---

## 🤖 Automation examples

A message with the job's name when a print finishes, or fails — a print you stop yourself counts as failed. It fires only when the status changes from `printing` or `paused`. So a restart or a printer back from offline sends nothing.

Paste it under **Settings → Automations & scenes → Create automation → ⋮ → Edit in YAML**, then put in your entity IDs (your printer's device page lists them) and your phone's notify action.

```yaml
alias: PrintBuddy print finished or failed
triggers:
  - trigger: state
    entity_id: sensor.x1c_00m00a000000001_print_status
    from: [printing, paused]
    to: [finished, failed]
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "{{ 'Print done' if trigger.to_state.state == 'finished' else 'Print failed' }}"
      message: "{{ states('sensor.x1c_00m00a000000001_current_print') }}"
```

Four more, for HMS messages, the chamber light, wet filament and a printer lost during a print: [Automations](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/automations.md).

---

## 📚 Documentation

The [overview](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/README.md) says what each page holds:

- **Set up:** [Configuration](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/configuration.md), [Printers](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/printers.md)
- **Use:** [Dashboard card](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/dashboard-card.md), [AMS and filament](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/ams-and-filament.md), [Spool inventory](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/spool-inventory.md), [Chamber](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/chamber.md), [Smart plugs](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/smart-plugs.md), [Automations](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/automations.md)
- **Look up:** [Entities](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/entities.md), [Actions](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/actions.md), [Glossary](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/glossary.md)
- **Help:** [How it works](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/how-it-works.md), [Troubleshooting](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/troubleshooting.md), [Updating](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/updating.md)

---

## 🔧 Troubleshooting

**PrintBuddy cannot be reached.**
Use the address you open PrintBuddy with in your browser, including the port. With PrintBuddy running as a Home Assistant app, use the host's address and the port the app shows, not `localhost`.

**The setup does not accept the key.**
Check that you pasted all of it. Where the form shows the three permissions, the key lacks those marked ✗: create a new one with all three.

**A button or a temperature does nothing on the printer.**
Turn on the printer's developer LAN mode (the *Developer mode* entity shows it) — see PrintBuddy's [Enabling Developer Mode](https://wiki.printbuddy.tech/getting-started/#enabling-developer-mode). It takes the printer off Bambu's cloud, and its access code changes: enter the new one in PrintBuddy.

**The card is missing in "Add card", or shows "Custom element doesn't exist".**
Reload the page (twice), or reset the companion app's frontend cache. The card needs no entry under *Resources*.

**Everything of a printer is unavailable.**
With *Print status* `offline`, PrintBuddy lost the printer: the card's *Check connection* says why. If *Print status* is unavailable too, PrintBuddy does not answer or no longer accepts the key: look under **Settings → Repairs**.

More, and what to add to a bug report (**⋮ → Download diagnostics** on the PrintBuddy entry): [Troubleshooting](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/documentation/troubleshooting.md).

---

## 🗑️ Removal

1. Remove the PrintBuddy printer cards from your dashboards: without the integration they show "Custom element doesn't exist".
2. Go to **Settings → Devices & services → PrintBuddy** and delete the entry with **⋮ → Delete**. Its devices, their entities and the stored API key go with it.
3. After an install from the Marketplace, Home Assistant asks at the last entry **Also uninstall PrintBuddy?**: choose **Uninstall**. If you chose **Keep**, open **PrintBuddy** on the Marketplace's **Installed** tab and choose **⋮ → Uninstall**. Then restart Home Assistant: **Settings → Repairs** offers it.
4. Optional: delete the API key in PrintBuddy (**Settings → API Keys**) if nothing else uses it.
5. With HACS: remove **PrintBuddy** there (its **⋮** menu → **Remove**). Installed manually: delete the `/config/custom_components/bambuddy/` folder. Then restart Home Assistant.

The recorded history of the removed entities stays until the recorder purges it, after 10 days by default (the recorder's `purge_keep_days`). Long-term statistics stay until you delete them under **Settings → Tools → Statistics** (before Home Assistant 2026.8: **Developer tools → Statistics**).

---

## ⚖️ Disclaimer

- **Not a PrintBuddy or Bambu Lab product.** This integration is an independent community project. Neither the PrintBuddy project nor Bambu Lab develops, endorses or supports it, and their support cannot help with it — use the [GitHub issue tracker](https://github.com/MikeWhileCoding/hacs_printbuddy/issues) instead. Problems with PrintBuddy itself belong to [its own project](https://github.com/vmhomelab/printbuddy/issues).
- **Names and logos.** PrintBuddy and its logo belong to the PrintBuddy project; Bambu Lab and the names of its printers are trademarks of their owner. They appear here only to name the software and the printers the integration connects to.
- **Status for information only.** The integration shows what PrintBuddy's REST API returns; values can be delayed or differ from PrintBuddy's own interface and the printer's display.
- **Use at your own risk.** The software is provided as is, without warranty, under the MIT License. Its controls act on a real printer: pause, stop and the other commands reach it through PrintBuddy — mind that in automations.

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](https://github.com/MikeWhileCoding/hacs_printbuddy/blob/main/LICENSE) file for details. It covers this project's code and documentation, not PrintBuddy's name and logo (`.github/readme/logo.png` and `custom_components/bambuddy/brand/`), which belong to the PrintBuddy project (see **Disclaimer**).
