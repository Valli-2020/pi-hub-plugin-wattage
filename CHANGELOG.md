# Changelog

All notable changes to this plugin are documented here. Releases follow
the repo-tag = version convention; each GitHub release ships the two
assets `pihub-plugin.json` and the versioned tarball.

## [1.7.0] - 2026-12-02

### Added
- **7d, 30d and 1y ranges** in the Power tab. The week graph uses
  5-minute averages (`data/week.json`, up to 2016 rows), month and year
  use hourly averages (`data/year.json`, up to 8760 rows). Key figures and
  costs (per kWh price, per day / month / year) work for every range.

## [1.6.1] - 2026-11-14

### Fixed
- The Power tab showed only the slim Hosts-view row instead of the chart,
  key figures and tables. The frame read `ph.surface` when its script
  started, but the dashboard only sets it with the init message that
  arrives afterwards; the frame now waits for it.

## [1.6.0] - 2026-11-14

### Added
- **Power tab in detail:**
  - Key figures for the selected range: now, average, min / max, energy
    used (from the Shelly counter when possible, else integrated), and a
    projection per day, month and year.
  - Costs next to the energy figures when *Energy price per kWh* is set
    (new settings *Energy price per kWh* and *Currency*, section *Total*).
  - *Shelly meters* table: relay state, role (mains or host), power,
    voltage, current, energy counter, temperature, last update.
  - *Hosts* table: source (agent CPU only, agent + base load, JSON source,
    Shelly), power, GPU, share of the total, last update — plus a *Rest*
    row (mains minus hosts: switch, router, disks …) when the hosts are not
    added to the total.
- History samples now also keep the Shelly energy counter.

## [1.5.1] - 2026-11-14

### Fixed
- The total pill now has the size and look of the core health pills in the
  header (26 px, same padding and font, a dot in front instead of the ⚡
  emoji); warn/bad colour it like a red health pill. Needs the new
  permission `ui.style` (approve the plugin again after the update).

### Changed
- Hosts view is much slimmer: the graph widget is one row with the current
  total, a small sparkline of the last hour (hover for earlier values) and
  the min–max. Axes, legend and range buttons stay in the Power tab.
- The Shelly panel is one line per meter: name with relay state, power,
  then voltage, current, energy, temperature and age as muted text.

## [1.5.0] - 2026-11-14

### Added
- **Total pill** in the header (`⚡ 69.3 W`): the Shelly meters without a
  host id; the tooltip shows the parts. A click opens the Power tab.
- **Toggle** *Add host readings to the total* (section *Total*, off by
  default): adds the host badges to the total. Leave it off when the hosts
  already hang behind the mains Shelly, or they are counted twice. Shellys
  with a host id count as host readings, not as mains.
- **Power graph**: a *Power* tab and a widget on the Hosts view, with 1 h,
  6 h and 24 h ranges, a line per mains Shelly and the hosts sum, the
  warn/bad limits and a hover readout. The last 24 h are kept in the
  plugin's `data/` folder and survive a restart.
- Setting *Show total in the header*.

### Changed
- New permissions `ui.header` (pill) and `ui.frame` (graph): the admin
  approves the plugin again after the update.

## [1.4.0] - 2026-11-14

### Added
- **Shelly meters**, read natively (Gen1 `/status`, Gen2+ `Shelly.GetStatus`;
  the generation is detected). New *Shelly meters* list in the Configure
  dialog: name, IP or URL, optional host id.
- A panel per Shelly above the host cards: power, voltage, current,
  lifetime energy (kWh), device temperature and relay state. Multi-channel
  devices (Plus 2PM) are summed; the Pro 3EM uses its total power.
- With a host id, the Shelly reading is also that host's card badge.
- Read-only: the plugin never switches a relay. Devices with a password
  show `HTTP 401` and are not supported yet.

## [1.3.0] - 2026-11-14

### Changed
- Every setting is now in the Configure dialog, grouped into Detection,
  Hosts, Badges and Polling. Needs Pi Hub 8.3.0.
- *Extra sources* and *Base load* (text settings) are replaced by one
  *Per-host settings* list: host id, source URL, JSON paths, base load and
  an optional agent port per host. Existing settings are converted
  automatically on upgrade.
- The poll interval now applies without a reload; saving settings polls again
  right away.

### Added
- Settings: show GPU badge, GPU badge threshold, stale-after polls.

## [1.2.0] - 2026-10-06

### Added
- **Base load** setting: per host, the watts the rest of the machine draws
  on top of the CPU. The badge then shows an estimate (`≈ 28 W`).

### Changed
- Host-agent readings without a base load are labelled `CPU 12.8 W` with a
  tooltip that they exclude board, disks, fans and PSU losses.

## [1.1.0] - 2026-10-06

### Changed
- **No per-host settings any more.** Hosts running the host agent are
  detected automatically on a fixed port; other JSON sources go into one
  *Extra sources* setting. The Configure form no longer lists host names.
- The GPU badge only appears when the GPU reports at least 0.1 W, so idle
  integrated GPUs stay quiet.

## [1.0.1] - 2026-10-06

### Changed
- Removed setup-specific names and the example IP from the config
  placeholder and docs; README, LICENSE and manifest follow the layout
  of the other Pi Hub plugins.

## [1.0.0] - 2026-10-06

### Added
- Power-draw badge (`42.5 W`) on every host card, read from a JSON URL
  per host (smart plug, Home Assistant, the bundled host agent, …).
- Optional GPU badge (`GPU 7.3 W`) from a second JSON path on the same URL.
- Warn / bad thresholds that colour the badge; stale or failed readings
  show a muted `— W` with the reason on hover.
- Read-only host agent (`agent/`) for Linux hosts: Intel RAPL (CPU, DRAM,
  integrated GPU), NVIDIA (`nvidia-smi`) and AMD (`amdgpu` hwmon).
