# BamBuddy → PrintBuddy: what is left

This repository is a fork of [Spegeli/hacs_bambuddy](https://github.com/Spegeli/hacs_bambuddy) at 2.2.0. The README, the pages under `documentation/`, the contributor documents and the issue forms already say PrintBuddy. Everything below is still BamBuddy's.

Until the code is renamed, the texts deliberately keep the identifiers that the code still uses: `bambuddy.*` actions, `custom_components/bambuddy`, `custom:bambuddy-printer-card`, entity IDs such as `sensor.bambuddy_total_prints`.

## 1. Does it work with PrintBuddy at all?

Checked against the source of PrintBuddy v0.2.5.6 (2026-12-11). Nothing here has run against a PrintBuddy server yet: what only a running one can show is at the end of this section.

- [ ] **Version gate: this blocks everything.** `/api/v1/updates/version` reports PrintBuddy's own number (`0.2.5.6`), no BamBuddy one, so `const.MIN_BAMBUDDY_VERSION = "1.2.5.7"` refuses every server at setup (`too_old`) and at every load (`bambuddy_too_old`). Set the floor to `0.2.5.6`: the first release where a key hears its real permissions, HMS severities are Bambu's alert levels and AMS humidity is in percent (0.2.5.5 has none of the three in full). `0.2.5.7b1` then passes.
- [ ] **Version-dependent behaviour: wording only.** PrintBuddy 0.2.5.6 is synced to BamBuddy 1.3.0 and carries everything the code and the pages attribute to 1.2.5.7 and 1.3.0 (AMS HT loading, AMS Lite serial, H2D Pro and X1E chamber, K profiles' 504, backup from `home_flag`, the assignment's `move`). None of it is a version check in the code. Replace every "BamBuddy 1.x" left in `documentation/`, `README.md` and `CONTRIBUTING.md` with PrintBuddy's numbering (`documentation/configuration.md` still says "BamBuddy 1.2.5.7 or newer").
- [ ] **H3C and AMS 3H (BamBuddy 1.3.1): three gaps.** PrintBuddy has the H3C as experimental, untested on hardware. Nothing errors, but:
  - The drying zone: PrintBuddy names the field `dry_zone_slots`, not `dryer_slots`, and sends no zone humidity or temperature. `models.drying_zone()` and `drying_filament()` stay empty.
  - The tool rack: the rack's slots have no `addr_id` and no `print_time_s`, so the rack and tool entities never appear (`models.tools()`).
  - `ams_type` only comes for the AMS 3H and an assignment has no `printer_model`: the code's fallbacks cover both.
- [x] **API still the same?** Yes. Every call of `api.py` exists with the same method, parameters and permission; all 16 permissions of `const.REQUIRED_SCOPES` and `OPTIONAL_PERMISSIONS` sit under the same four toggles; `/auth/me` answers in the same shape; the key goes in `X-API-Key` as before. The toggle names (Read Status, Control Printer, Manage Maintenance, Manage Inventory) and the menu paths (**Settings → API Keys**, **Settings → Authentication**, **Settings → General**) are the same in PrintBuddy's interface. New in PrintBuddy: a key can be limited to some printers (`printer_ids`).
- [x] **Live connection.** `/api/v1/ws` and `/auth/ws-token` are the same, and PrintBuddy sends all six messages `live.py` handles.
- [x] **Update check.** Works as it is: the server asks `vmhomelab/Printbuddy`'s releases itself and answers with the same fields. What still says BamBuddy (the update's title in `update.py`, the device's manufacturer and model in `entity.py`) belongs to the rename.
- [ ] **Printers that are not Bambu Lab's.** PrintBuddy's printer list has a `provider`: `bambu`, `klipper`, `mainsail`, `fluidd`, `prusalink`, `prusaconnect`, `elegoo_sdcp`, `octoprint`. Today setup offers all of them and gives each a Bambu printer's entities; speed, airduct mode, clear HMS, skip objects and K profiles answer HTTP 500 for one that is not Bambu's. In steps:
  - [ ] Hide them: keep only `provider == "bambu"` (a missing field counts as Bambu) in `BamBuddyClient.get_printers()`, which every caller goes through.
  - [ ] Later, read-only: take what a printer can do from `provider` and the status fields, not from `model` (`models.py`), and leave out the Bambu-only platforms. `vmhomelab/ha-printbuddy-integration` has a small allow-list per provider to go by (`entity_availability.py`, MIT).
  - [ ] Controls per provider after that.
- [x] **Upstream issue references.** PrintBuddy carries the fixes for `maziggy/bambuddy#3335`, `#3348` and `#3404`, and has `#2902`'s filament tables (not compared line by line with BamBuddy's).
- [ ] **Sensors PrintBuddy's own integration has and this one does not** (optional): Obico's AI detection (`/obico/status`), Panda Breath (`/settings/panda-breath/status`) and the MQTT relay (`/settings/mqtt/status`). All three need `settings:read`, which Read Status already gives.
- [ ] **With a running server**, once the floor is set: HMS severities and humidity from a real printer; the version a beta or daily build reports; what a key limited to some printers gets; the H3C; a printer that is not Bambu's.

## 2. Rename in the code

- [ ] **Decide the domain first.** `printbuddy` is taken: [vmhomelab/ha-printbuddy-integration](https://github.com/vmhomelab/ha-printbuddy-integration) is PrintBuddy's own integration (read-only: sensors, binary sensors, camera; 0.2.1, no release), and Home Assistant allows one integration per domain. Either another domain, so both can be installed, or agree with its maintainers that this one takes its place. The items below say `printbuddy` until that is decided.
- [ ] Folder `custom_components/bambuddy/` → `custom_components/printbuddy/`
- [ ] `const.DOMAIN = "bambuddy"` → `"printbuddy"`. This renames every action (`bambuddy.*` → `printbuddy.*`), the storage keys and the entity ID prefixes. A new domain has no installs to migrate; the entry migrations and `renames.py` inherited from BamBuddy 1.x/2.x can probably go.
- [ ] `manifest.json`: `domain`, `name`, `codeowners` (`@Spegeli`), `documentation`, `issue_tracker`; decide on `version`
- [ ] `hacs.json`: `name`
- [ ] Python names: `BamBuddyClient`, `MIN_BAMBUDDY_VERSION` and the other `BamBuddy*`/`BAMBUDDY_*`/`bambuddy_*` names (about 1,900 mentions across `custom_components/`, most of them comments and docstrings)
- [ ] Translation keys and issue IDs that carry the name: `not_bambuddy`, `bambuddy_too_old`, `bambuddy_refused`, `bambuddy_online`, `bambuddy_update`, `bambuddy_name`, `bambuddy_auto_off`, `bambuddy_static`
- [ ] Entity IDs: `bambuddy_smart_plug_<code>` and the server device's `sensor.bambuddy_*`
- [ ] User-facing strings: `strings.json`, `translations/en.json`, `translations/de.json` (about 120 mentions each), `services.yaml`, `icons.json`
- [ ] `pyproject.toml` (mypy's package), `.gitattributes`
- [ ] `.github/scripts/bambu_filaments.py`: output path

## 3. Dashboard card

- [ ] `cards/src/`: element names `bambuddy-printer-card` and `bambuddy-printer-card-editor`, the card's name in the picker, `DOCS_URL` in `register.ts` (still Spegeli's README)
- [ ] `cards/src/translations/en.ts` and `de.ts` (68 mentions each)
- [ ] `cards/package.json` name and description, `cards/build.mjs` output path
- [ ] Bundle file `frontend/bambuddy-card.js` → rename, and its URL in `cards.py`
- [ ] Rebuild and commit the bundle: `npm --prefix cards run build`

## 4. Tests and CI

- [ ] `tests/`: imports of `custom_components.bambuddy`, the domain in fixtures and assertions, the pinned strings (about 4,000 mentions); `cards/test/` likewise
- [ ] Workflows: paths in `_validate_minimum.yml`, `_validate_newest.yml` (`--cov=custom_components.bambuddy`), `_validate_repository.yml` and `release.yml`, with what `tests/test_workflows.py` pins of them
- [ ] Issue form field IDs `bambuddy_version` and `bambuddy_auth` (`bug_report.yml`, pinned in `tests/test_issue_templates.py`), and the version placeholder `1.2.5.7`

## 5. Texts that wait for the code

Change these together with the rename above, then delete this section.

- [ ] `bambuddy.*` actions in `documentation/actions.md` (headings and anchors), `automations.md`, `ams-and-filament.md`, `spool-inventory.md`, `dashboard-card.md`
- [ ] `custom_components/bambuddy` paths in `README.md`, `documentation/updating.md`, `CONTRIBUTING.md`, the pull request template
- [ ] `custom:bambuddy-printer-card` in `documentation/dashboard-card.md`
- [ ] Entity IDs and keys in `documentation/entities.md` and `smart-plugs.md`
- [ ] The example hosts `bambuddy.local` and `bambuddy.example` in tests and fixtures (the pages already use `printbuddy.example.com`)

## 6. Pictures

- [ ] `.github/readme/logo.png` and `custom_components/bambuddy/brand/` (`icon.png`, `icon@2x.png`, `logo.png`, `logo@2x.png`) are BamBuddy's logo: replace with PrintBuddy's, with the project's permission. PrintBuddy's are in its repository under `static/img/` (`printbuddy_icon.png` 1024×1024, `printbuddy_logo*.png` 1129×427, `printbuddy_logo.svg`); its licence (AGPL-3.0) says nothing of the logo or the name.
- [ ] `.github/readme/cards/*.png` and `documentation/images/*.png`: new screenshots once the card says PrintBuddy

## 7. Repository and links

State on 2026-12-11.

- [ ] Issues are still off on this fork (GitHub's default for forks), but the README, the forms and `manifest.json` send people to them: turn them on under **Settings → General → Features**
- [ ] Private vulnerability reporting, which `SECURITY.md` and the issue chooser link to, is still off: turn it on under **Settings → Security**
- [ ] No release and no tag yet: the README's release badge, the Marketplace/HACS install and "latest release" in the pages need a first one
- [ ] A place for questions. The links to the BamBuddy integration's forum thread and Reddit post are removed, nothing replaces them yet. PrintBuddy has no discussions, only a Discord (its README and its website give different invitations)
- [ ] Repository homepage on GitHub still points to the BamBuddy integration's forum thread
- [ ] **The deep links into PrintBuddy's wiki are broken.** Every path under `wiki.printbuddy.tech` redirects to one page, `www.printbuddy.tech/wiki-en`, which has no developer-mode section, no page on API keys and no API reference. The bare `https://wiki.printbuddy.tech` (`README.md`, `documentation/configuration.md`) is fine. Replace or drop:
  - `…/getting-started/#enabling-developer-mode` in `README.md` and `documentation/troubleshooting.md`. Nearest page: `www.printbuddy.tech/guides/bambu-lab-setup-en`, which names Developer Mode but not the steps the text promises
  - `…/features/api-keys/` in `documentation/configuration.md`: nothing replaces it
  - `…/reference/api/` in `.github/ISSUE_TEMPLATE/feature_request.yml` (twice): the server's own `/docs` page is the API reference
- [ ] The app, [vmhomelab/printbuddy-ha-addon](https://github.com/vmhomelab/printbuddy-ha-addon): port 8000 and `http://homeassistant.local:8000` are right (it runs on the host's network). But its users open PrintBuddy through Home Assistant's Ingress and are shown no port, so "the address you open PrintBuddy with" and "the port the app shows" (`README.md`, `documentation/configuration.md`, `troubleshooting.md`) mislead them: name port 8000 outright
- [x] `SECURITY.md`'s link to `vmhomelab/printbuddy/blob/main/SECURITY.md` is right, and that policy is PrintBuddy's own

## 8. When all of it is done

- [ ] Remove the work-in-progress note from the README (`tests/test_readme.py` pins it) and delete this file
- [ ] Keep the credit to Spegeli/hacs_bambuddy and the MIT `LICENSE` with its copyright line
