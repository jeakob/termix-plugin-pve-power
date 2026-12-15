# Changelog

## 0.8.4

### Fixed

- The power buttons are back on your linked hosts after upgrading Termix. If the plugin couldn't read the guests it had saved, it started empty and no host showed the buttons.
- The host buttons and the Proxmox Power entry in the sidebar show their proper icons again instead of a puzzle piece. Termix 26.11 only recognises the standard Lucide icons.

### Changed

- Your saved guests are now kept in Termix's own database instead of a `vm.json` file, so a Termix upgrade can no longer leave the plugin unable to read them.
- Updating asks you to approve one new permission, `kv:own`, for that.
- On first start the plugin copies your guests from `vm.json` into the database. The file stays where it is as a backup. If the file can't be read, you still get the warning from 0.8.3 and the plugin tries it again on the next start, until you add a guest.
- If buttons are missing after the update, refresh the page. If that doesn't help, reinstall the plugin and add your guests again.

## 0.8.3

### Fixed

- Fixed the plugin failing to start ("did not start: EACCES: permission denied, open '.../pve-power/vm.json'") after upgrading from 0.8.0 or earlier. Those versions saved your guests as the Termix server's user. Since 0.8.1 the plugin runs as its own user and could not read that file.
- When the saved file cannot be read, the plugin now starts with no guests, keeps the old file as `vm.json.unreadable-*` so it cannot be overwritten, and shows a warning in the Proxmox Power tab.
- To get your saved guests back, run this once, before adding guests again, then restart the plugin. `/app/data` is the default Docker data folder; replace `<termix-container>` with your container name: `docker exec -u 0 <termix-container> sh -c 'cd /app/data/plugin-data/pve-power && chown --reference=. vm.json.unreadable-* && mv vm.json.unreadable-* vm.json'`
- A leftover temporary state file that the plugin cannot write no longer blocks saving.

## 0.8.2

### Changed

- Needs Termix 26.11.1 or later instead of 26.11.2. The plugin only uses plugin API 2.1, so it now asks for that.

## 0.8.1

### Changed

- Moved to Termix plugin API 2. The plugin now needs Termix 26.11.2 or later, and its backend runs in its own sandboxed process.

## 0.8.0

### Changed

- Host actions now name the guest type: **Start LXC**, **Stop LXC** and **Start LXC + SSH** for containers, **Start VM**, **Stop VM** and **Start VM + SSH** for virtual machines, replacing the **PVE** wording.
- Choosing a guest in setup now pre-selects the Termix connection host whose address matches the guest's Proxmox name. You can still change it, and nothing is pre-selected when no host or more than one host matches.
- The connection host list shows each host's address and no longer offers hosts that are already linked to another guest.

### Added

- Choose which host actions appear. Each user can switch **PVE Power**, **Start + SSH**, **Start** and **Stop** on or off under **Host actions** in the Proxmox Power tab.
- A saved guest with no connection host shows a **Link to …** button when a Termix host's address matches its Proxmox name.

### Fixed

- Host actions now appear or disappear right after you save or remove a guest, instead of up to 30 seconds later.

## 0.7.0

### Added

- Manage a linked guest from its SSH host page. The **PVE Power** sidebar action opens a focused view with guest status and Start, Stop, Restart, and Edit host controls. On Termix 26.11.1 or newer, the host overview can also show these controls in a movable tile.
- Open Proxmox Power on phones and tablets with Termix Mobile 2.0. Linked hosts also have a controls view in the mobile host menu.

### Changed

- Show the last known guest state as soon as the host controls open, then refresh that guest from Proxmox.
- Shorten the linked host actions to **PVE Power**, **Start PVE + SSH**, **Start PVE**, and **Stop PVE** so they fit in the sidebar.
- Open **Start PVE + SSH** in a temporary tab and hand off to the terminal when the guest is ready, leaving the host page free of the waiting screen.

### Fixed

- Keep the host overview tile compatible with Termix Mobile 2.0.
- Leave automatic shutdown off when both the idle CPU threshold and maximum uptime are set to zero.

## 0.6.9

### Fixed

- The Proxmox host list in guest setup was empty. Hosts now appear when **Proxmox Power** is enabled in their host editor; the bundled Proxmox Integration switch is no longer required. Guest setup now says this under the host field.

### Changed

- Both shutdown rules can be 0, so a guest can be started and stopped without automatic shutdown.


## 0.6.8

### Changed

- Add screenshots and a usage guide to the docs.
- Move all interface text into `locales/en.json`, ready for translation.
- Document every API route with OpenAPI.
- Remove an unneeded import query from the shutdown policy module.


## 0.6.7

### Changed

- Explain what the plugin does and the problem it solves in the README.
- Remove an unused packaging script.


## 0.6.6

### Changed

- Keep Termix’s SSH terminal as the default host-row action; guest start-and-connect remains an explicit host-menu action.


## 0.6.5

### Changed

- Document authenticated API-based webhook integrations in the Proxmox Power page.


## 0.6.4

### Changed

- Add a Proxmox Power host setting under Protocols and Plugins.
- Require both Proxmox Integration and Proxmox Power to be enabled for a source host.


## 0.6.3

### Changed

- Show only SSH-enabled hosts marked with Termix Proxmox integration in the Proxmox host selector.


## 0.6.2

### Changed

- Give the connect, start and shutdown host actions their own icons.
- Show the start-and-connect action only on hosts linked to a Proxmox guest, not on every SSH host.
- Opening a linked host whose guest is already running now connects straight away instead of waiting as if the guest had just started.

## 0.6.1

### Changed

- Add a Start Proxmox guest action that starts a linked guest without opening a terminal.

## 0.6.0

### Changed

- Rename the plugin to Proxmox Power with the ID `pve-power`. Saved guests must be added again.

## 0.5.8

### Changed

- Refresh the host list once linked guests load so the shutdown action appears without reopening Termix.

## 0.5.7

### Changed

- Add a Shut down Proxmox guest action to linked hosts in the host list.

## 0.5.6

### Changed

- Wait for a freshly started linked guest to accept SSH before opening its terminal.

## 0.5.5

### Changed

- Route host row clicks through a connection tab because Termix skips host action `run` handlers for row clicks.

## 0.5.4

### Changed

- Register the wake action even when Termix loads plugins before the user signs in.

## 0.5.3

### Changed

- Fetch saved host links on each host click so a new link takes effect without reloading Termix.

## 0.5.2

### Changed

- Let a linked host connect again while its guest is already running and monitored.

## 0.5.1

### Changed

- Reload the guest policy module on live plugin updates so connection host links are saved correctly.

## 0.5.0

### Changed

- Link a saved Proxmox guest to a Termix SSH host and start it automatically when that host is opened.
- Show a host action for linked guests and leave already running guests unchanged.

## 0.4.3

### Changed

- Show the Proxmox guest name on saved guest cards, including guests saved before this update.

## 0.4.2

### Changed

- Give the guest setup and saved guest cards reliable responsive spacing and a prominent uptime shutdown countdown.

## 0.4.1

### Changed

- Show a live countdown to the maximum uptime limit and progress toward the five low CPU checks.

## 0.4.0

### Changed

- Add a manual graceful Stop guest action for running VMs and LXC containers.
- Give guest setup and saved guest status separate panels with clearer actions and metrics.

## 0.3.1

### Changed

- Refresh the status of saved guests even when automatic shutdown is off.
- Allow explicitly monitoring an already running guest.

## 0.3.0

### Changed

- Request `users:impersonate` so background shutdown checks can run as the user who started each guest.
- Save and monitor multiple guests independently, migrating the existing guest and armed state.

## 0.2.0

### Changed

- Use a new plugin ID to load the corrected backend separately from earlier development installs.

## 0.1.4

### Changed

- Validate the selected guest in the start request, preventing stale configuration from producing an invalid Proxmox path.

## 0.1.3

### Changed

- Start the guest currently selected in the form and report backend failures in the tab.

## 0.1.2

### Changed

- Include LXC containers in discovery and support their start, status, and graceful shutdown commands.

## 0.1.1

### Changed

- Select a Termix SSH host and a named Proxmox QEMU VM from dropdowns.

## 0.1.0

### Changed

### Added

- Start one Proxmox VM and request graceful shutdown after sustained idle CPU use or a maximum uptime.
