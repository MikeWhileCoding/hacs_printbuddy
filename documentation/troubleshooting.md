# Troubleshooting

Find the words on your screen, then the cause and the fix.

[← Documentation](README.md)

**On this page:** [Setup](#setup) · [Printers and controls](#printers-and-controls) · [Live updates and camera](#live-updates-and-camera) · [Dashboard card](#dashboard-card) · [Connection check](#connection-check) · [Repairs notices](#repairs-notices) · [A printer paused itself](#a-printer-paused-itself) · [Known limitations](#known-limitations) · [Debug logging](#debug-logging) · [Report a bug](#report-a-bug)

## Setup

Each heading is the message as the form or the entry shows it.

### PrintBuddy does not answer at this address, or cannot be reached

**Cause:** the address is wrong, or PrintBuddy is not running. The form says *does not answer at this address*, the entry *cannot be reached*.

**Fix:** use the address you open PrintBuddy with in your browser, including the port. With the app: the host's address and the port it shows, not `localhost`.

### PrintBuddy … is too old

**Cause:** the integration needs BamBuddy 1.2.5.7 or newer.

**Fix:** update PrintBuddy, then try again. On the entry, that is **⋮ → Reload**.

### PrintBuddy does not accept this API key

**Cause:** the key is incomplete or no longer valid.

**Fix:** Check that you pasted all of it. PrintBuddy shows a key only once: without it, [create a new one](../README.md#create-an-api-key).

### The API key you entered lacks permissions

**Cause:** the form marks the three permissions: the key lacks those marked ✗.

**Fix:** PrintBuddy cannot add them. Create a new key with **Read Status**, **Control Printer** and **Manage Maintenance**.

### PrintBuddy knows this API key, but its owner is deactivated or deleted

**Cause:** the user who created the key cannot sign in any more.

**Fix:** sign in to PrintBuddy as an active user and create a new key with the three permissions.

### PrintBuddy does not use https at this address

**Cause:** the address starts with `https://`, but PrintBuddy answers plain HTTP there.

**Fix:** enter it with `http://`, such as `http://192.168.1.20:8000`.

### PrintBuddy's certificate could not be verified

**Cause:** PrintBuddy uses a self-signed certificate, or one Home Assistant does not trust.

**Fix:** for a self-signed certificate, turn off **Verify SSL certificate**.

### Leave the user name and password out of the address

**Cause:** the address holds a login, such as `http://user:password@host`.

**Fix:** remove it. The integration signs in with the API key.

### No PrintBuddy answers at this address

**Cause:** something answers there, but not PrintBuddy, or a PrintBuddy older than BamBuddy 1.2.5.7.

**Fix:** check the address and the port, and PrintBuddy's version.

### This address answered with an error

**Cause:** a login page, a proxy or another server answers there, not PrintBuddy.

**Fix:** enter PrintBuddy's own address and port, not one behind a login.

### This PrintBuddy server is already set up

**Cause:** an entry for this address exists.

**Fix:** use that entry. To add or remove printers, choose **Configure** on it.

### This address already belongs to the entry

**Cause:** in **⋮ → Reconfigure** you entered the address of another PrintBuddy entry.

**Fix:** use that entry. To change its printers, choose **Configure** on it.

### Every printer of this PrintBuddy server is set up already

**Cause:** another entry holds all of this server's printers. Setup offers a printer in one entry only.

**Fix:** to reach the server at another address, use **⋮ → Reconfigure** on that entry. To add or remove printers, choose **Configure** there.

### More on setup

- **The part in brackets** after the entry's message, such as `(GET /updates/version: ClientConnectorDNSError)`, is for a bug report.
- **You ticked a permission marked ✗?** The key's owner may not do it: give them that right in PrintBuddy, or create the key as a user who has it.
- **A key that worked and stopped:** [When the key stops working](configuration.md#when-the-key-stops-working).
- **Two servers:** [A second PrintBuddy server](configuration.md#a-second-printbuddy-server).

## Printers and controls

### A button or a temperature does nothing on the printer

**Cause:** the printer's [developer LAN mode](glossary.md#developer-lan-mode) is off. PrintBuddy passes a command on without waiting, so it can be accepted and still be ignored. The *Developer mode* entity shows the mode.

**Fix:** on the printer's screen, under **Settings → Network** (or **WLAN**), turn on first **LAN Only Mode**, then **Developer Mode**. PrintBuddy's wiki shows it: [Enabling Developer Mode](https://wiki.printbuddy.tech/getting-started/#enabling-developer-mode).

- It takes the printer off Bambu's cloud. Bambu Handy and printing through the cloud no longer reach it; printing over your home network does.
- Its [access code](glossary.md#access-code) changes: enter the new one in PrintBuddy.

Check PrintBuddy's own printer page too: if it cannot control the printer, neither can Home Assistant.

### PrintBuddy did not answer in time, or refused the command

**Cause:** PrintBuddy took longer than 10 seconds, or said no. A command that timed out may still reach the printer.

**Fix:** watch the printer before you send it again. For a refusal, PrintBuddy's text after the colon says why; if PrintBuddy's own page cannot do it either, neither can Home Assistant.

### Everything of a printer is unavailable

**Cause and fix** depend on what *Print status* says:

| You see | Cause | Fix |
|---|---|---|
| *Print status* `offline` | PrintBuddy lost the printer: off, asleep or out of the network | The [Connection check](#connection-check) says which |
| *Print status* unavailable too | PrintBuddy does not answer, or no longer accepts the API key | The PrintBuddy server's *Connection* sensor turns off within a minute. For a key, see **Settings → Repairs** |
| **Settings → Repairs** says *No longer in PrintBuddy* | PrintBuddy does not list the printer; the card says so too | [The notice](#no-longer-in-printbuddy) |

### A printer has only a few entities, and its name shows no model

**Cause:** PrintBuddy has no model stored for it. It detects none for a printer added by hand, and the integration cannot find it out.

**Fix:** open the printer in PrintBuddy, enter its model and save. Within a minute the device gets the model in its name and the entities that model has.

Entities created before keep their entity IDs, which say `printer` in place of the model (`sensor.printer_<serial>_print_status`).

### No SD card, or No USB drive

**Cause:** the printer has no storage in it. PrintBuddy cannot send prints to it, and prints are archived without a thumbnail.

**Fix:** insert a microSD card or a USB drive, whichever the printer takes. See [Head and chips](dashboard-card.md#head-and-chips).

## Live updates and camera

### Changes show only seconds later

**Cause:** the integration hears of a printer's changes through PrintBuddy's [live connection](glossary.md#live-connection), its WebSocket, and that connection does not open. Meanwhile everything goes on with the 10-second read.

**Fix:** on the PrintBuddy entry, open **Configure → Settings → Live updates**. The page tests the connection:

- **`HTTP 404`:** no WebSocket answered at PrintBuddy's address. PrintBuddy answers 404 when the request reaches it without the WebSocket upgrade. That usually means a proxy in front of it does not pass WebSockets.
- **`HTTP 403`:** the connection was refused. PrintBuddy refuses the socket when its token is missing or not valid, and the token when the API key's owner may not connect. A proxy can refuse either.
- ***no answer within 10 seconds*:** nothing answered the request in time. Often a proxy holds WebSocket requests, or PrintBuddy is busy.
- **Any other text** says what failed.

Behind a proxy that will not pass WebSockets, turn **Use live updates** off there: the integration then stops trying.

The entry's diagnostics (**⋮ → Download diagnostics**) show the same under `live`: `enabled`, `connected`, `last_error`.

### The camera shows nothing

**Cause:** the printer's live view is off, or another app holds the camera. Most printers allow one camera connection at a time.

**Fix:** turn the printer's live view on, and close Bambu Studio's or Bambu Handy's camera view.

### Scan QR asks for a photo instead of showing the camera

**Cause:** browsers give a page the camera only over HTTPS (or on `localhost`).

**Fix:** any one of these:

- Open Home Assistant over HTTPS.
- Scan in the Home Assistant app: its scanner works without.
- In Chrome or Edge, add your Home Assistant's address at `chrome://flags` (Edge: `edge://flags`) → *Insecure origins treated as secure*.
- Take the photo: a photo of the label works everywhere.

## Dashboard card

### The card is missing in "Add card", or shows "Custom element doesn't exist"

**Cause:** the browser or the app still holds the old frontend.

**Fix:** reload the page (twice), or reset the companion app's frontend cache. The card needs no entry under *Resources*: the integration loads it itself.

### A card says the printer is no longer available

**Cause:** the card remembers the printer's device, and deleting the PrintBuddy entry deletes its devices. A new setup creates new ones.

**Fix:** open the card's settings and choose the printer again.

To change the PrintBuddy server's address or key, use **⋮ → Reconfigure** on the entry instead. It keeps the devices and cards of the printers found at the new address.

## Connection check

PrintBuddy checks its ports and its connection to the printer, and the card says what is wrong and what to do. It sends the printer no command.

**Start it:** with **Check connection** in the card's ⋮ menu, or on the offline view. As an action: [`bambuddy.run_diagnostic`](actions.md#bambuddyrun_diagnostic). It usually takes a few seconds, at most half a minute.

**The result** is *No problems found*, *The printer should work, but … needs attention*, or the number of problems. A check that could not run says *Not checked*, and one marked *Usually follows from the problem above* needs no fix of its own.

| Check | `id` | A failure means | What to do |
|---|---|---|---|
| Control (port 8883) | `port_mqtt` | The printer cannot be reached | Is it on, and at the same IP address? Is a firewall blocking the port? |
| File transfer (port 990) | `port_ftps` | PrintBuddy cannot send prints | Unblock port 990. If the port is open but the service hangs, restart the printer |
| Camera (port shown) | `port_rtsps` | No live view. Printing still works | Check that nothing blocks the port: 6000 on the A1 mini, A1, A2L, P1P and P1S, else 322; the row names the one PrintBuddy checks. More: [The camera shows nothing](#the-camera-shows-nothing) |
| macOS: local network | `macos_local_network` | macOS silently blocks the connection | See below |
| Container network | `network_mode` | PrintBuddy runs on a bridge network | Printer discovery needs host networking (`network_mode: host`) |
| Subnet | `subnet` | Printer and PrintBuddy are on different subnets | This works only with routing between them |
| Files on external storage | `external_storage` | Prints cannot be sent, or lose their thumbnail | See below |
| Credentials | `mqtt_auth` | Reachable, but not connected | Read the access code on the printer's screen and enter it again in PrintBuddy |
| Developer mode (LAN) | `developer_mode` | The printer takes no commands | [Turn on developer LAN mode](#a-button-or-a-temperature-does-nothing-on-the-printer) |
| Status reports | `printer_publishing` | Connected, but the printer reports nothing | Usually the serial number in PrintBuddy is mistyped. Case matters |

**Credentials:** the [access code](glossary.md#access-code) changes whenever LAN Only or Developer Mode is switched. A refusal can also mean a wrong serial number.

**macOS:** run PrintBuddy's update script (`install/update_macos.sh`) and restart PrintBuddy. Where the check asks for it, allow PrintBuddy's Python under System Settings → Privacy & Security → Local Network.

**Files on external storage:**

| The check says | What to do |
|---|---|
| No SD card or USB drive | Insert one: prints cannot be sent without it |
| Off on the printer | Turn on *Store sent files on external storage*, in the printer's print settings or the slicer's Device tab. Without it archives get no thumbnail |
| The last print sat in internal storage | Start prints from PrintBuddy, or use *Send* with *External* in the slicer |
| The last print came from the printer's own storage | Start prints from PrintBuddy or the slicer |
| Cannot be set on the P1 | Nothing to do |

## Repairs notices

The integration raises three notices under **Settings → Repairs**. A refused key has its own: [When the key stops working](configuration.md#when-the-key-stops-working).

### No longer in PrintBuddy

**Cause:** the PrintBuddy server no longer lists the printer. Most likely it was removed there.

**Fix:**

- If you no longer need it here, choose **Remove printer**. The printer, its AMS units and smart plugs and their entities leave Home Assistant; nothing changes in PrintBuddy.
- If PrintBuddy lists it again, close the notice: the printer comes back by itself within a minute.

More: [Add and remove printers](configuration.md#add-and-remove-printers).

### Names come from PrintBuddy

**Cause:** you renamed a printer or an AMS unit in Home Assistant. Those names come from PrintBuddy, so they went back.

**Fix:** rename it in PrintBuddy: Home Assistant follows within a minute. See [Names](entities.md#names).

### AMS entity IDs renamed

**Cause:** PrintBuddy now reports an AMS serial number it did not report before. The unit keeps its device, entities and history, and its entity IDs carry the serial.

**Fix:** update the automations, scripts and dashboards that use the old IDs; the notice lists them. The PrintBuddy card finds the units by itself.

Then choose **Done**: the list goes with the notice. IDs you changed yourself stay.

More: [When a unit is replaced or moved](ams-and-filament.md#when-a-unit-is-replaced-or-moved).

## A printer paused itself

*Print status* says `paused`, and *Print stage* says why. The card shows it as the job's state.

1. Read the printer's [HMS](glossary.md#hms) message, if it has one: the card's chip, or the *HMS errors* sensor.
2. Deal with the cause at the printer.
3. Check the print, then resume or stop it: the message's answer in the card, or *Resume print*.

| *Print stage* | State | What to look at |
|---|---|---|
| Paused: filament ran out | `paused_filament_runout` | Load new filament: [Load and unload](ams-and-filament.md#load-and-unload) |
| Paused: AMS offline | `paused_ams_offline` | Is the AMS plugged in? |
| Paused: front cover fell off | `paused_front_cover` | The front cover |
| Paused: nozzle clog | `paused_nozzle_clog` | The nozzle |
| Paused: nozzle clumping | `paused_nozzle_clumping` | The nozzle, and the print |
| Paused: first layer error | `paused_first_layer` | The first layer |
| Paused: step loss | `paused_step_loss` | The print so far |
| Paused: cutter error | `paused_cutter` | The filament cutter |
| Paused: hotend fan too slow | `paused_hotend_fan` | The hotend fan |
| Paused: nozzle temperature malfunction | `paused_nozzle_temperature` | The HMS message |
| Paused: heatbed temperature malfunction | `paused_bed_temperature` | The HMS message |
| Paused: chamber temperature problem | `paused_chamber_temperature` | The HMS message |
| Paused by G-code, Paused by M400 | `paused_by_gcode`, `m400_pause` | The print file asked for it. Resume when ready |
| Paused by the user | `paused_by_user` | Someone paused it, here or at the printer |

- *Clear HMS errors* removes only the message: a fault the printer still sees comes back ([HMS messages](dashboard-card.md#hms-messages)).
- An AI detection can pause a print too. For a false alarm, turn its switch off during the print: [AI detection](entities.md#ai-detection).
- All the stages: [Print status, stage and AMS status](entities.md#print-status-stage-and-ams-status).

## Known limitations

### What comes from PrintBuddy

- **Through PrintBuddy only.** The integration shows what PrintBuddy knows; if PrintBuddy loses a printer, so does Home Assistant. Commands go to PrintBuddy, which passes them to the printer without waiting.
- **What PrintBuddy cannot do, neither can the integration:** start a print, change the plate type, send raw G-code; before BamBuddy 1.3.0 also load from an AMS HT.
- **No soft limits on moves.** The printer's firmware does not stop them at its build volume: [`bambuddy.move_axis`](actions.md#bambuddymove_axis).
- **[Filament Track Switch](glossary.md#filament-track-switch):** a load from an AMS slot must name the nozzle to feed, which `bambuddy.load_filament` and the card do not ask. Load it on the printer or in PrintBuddy. The external spools load.
- **Firmware and PrintBuddy updates** are shown, not installed.
- **Live updates need PrintBuddy's WebSocket.** A reverse proxy in front of PrintBuddy must pass WebSockets on the address you gave; without them the status is up to 10 seconds old. **Configure → Settings → Live updates** tests it. Some values the live connection does not report on their own: [What is not pushed](how-it-works.md#what-is-not-pushed).

### Until PrintBuddy reports it

- **AMS Lite without its serial number:** BamBuddy 1.2.5.7 does not report it ([maziggy/bambuddy#3348](https://github.com/maziggy/bambuddy/issues/3348); BamBuddy 1.3.0 does). Until yours does, the AMS Lite's entity IDs carry the printer's serial number and the unit's letter (`sensor.ams_lite_0309da000000002_a_slot_1`). Once PrintBuddy reports it, they are renamed once and **Settings → Repairs** lists them: see [AMS units](entities.md#ams-units). A unit PrintBuddy reports with the serial "N/A" is treated the same way, until PrintBuddy reports its real serial.
- **The H3C, part of it:** it needs BamBuddy 1.3.1. Loading from an external input is not there yet: load at the printer. The 2.85 mm TPU tool is loaded at the printer through its slot's bypass feed.
- **H3C: the AMS 3H's spools under External 1–9:** the printer itself says the AMS 3H is not connected and lists its spools under the external inputs. PrintBuddy and Home Assistant show what it reports. Check the AMS 3H's cable and restart the printer.
- **Chamber of the H2D Pro and the X1E with BamBuddy 1.2.5.7:** it reports no chamber temperature or heater for an H2D Pro, and no chamber heater for an X1E ([maziggy/bambuddy#3335](https://github.com/maziggy/bambuddy/issues/3335); BamBuddy 1.3.0 does). Until yours does, the H2D Pro has no *Chamber temperature*, and neither has a *Chamber target temperature*. Once PrintBuddy reports them, the PrintBuddy entry reloads once by itself and the entities come.

### In Home Assistant

- **Printer names come from PrintBuddy:** rename a printer or AMS unit there. A name given in Home Assistant goes back within a minute: [Names](entities.md#names).
- **Cast** does not show the dashboard card: Home Assistant Cast loads no integration's own modules.
- **No icon before Home Assistant 2026.3:** older versions take an integration's icon only from Home Assistant's brands repository, which has none for PrintBuddy. From 2026.3 on, the integration brings its own.

## Debug logging

A debug log shows what the integration is doing. Turn it on in one of two ways:

- **For one problem:** on the PrintBuddy integration page choose **⋮ → Enable debug logging**, reproduce the problem, then disable it. The log downloads.
- **From the start:** add this to `configuration.yaml`, restart and reproduce:

```yaml
logger:
  logs:
    custom_components.bambuddy: debug
```

The log holds no secrets, also at debug level. It leaves out the API key, the camera's stream token, a printer's access code, a camera address's login, and a smart plug's logins and tokens. Printer names do appear.

For a card problem, also open the browser's developer tools (F12), reload the page and copy what **Console** shows.

## Report a bug

[Open a bug report](https://github.com/MikeWhileCoding/hacs_printbuddy/issues/new?template=bug_report.yml) and add the diagnostics:

1. On the PrintBuddy entry, choose **⋮ → Download diagnostics**.
2. Add the file to the report. Use the entry's, not a device's: Home Assistant names a device's file after the device, serial number included.

What they leave out: [Privacy](how-it-works.md#privacy).

## See also

- [Configuration](configuration.md)
- [How it works](how-it-works.md)
- [Updating](updating.md)
