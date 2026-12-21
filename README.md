# NEXUS TERMINAL V4.0

**The Ultimate Operator Environment** — a self-contained, cyberpunk-themed terminal and workstation simulation built with HTML, CSS, and vanilla JavaScript.

> NEXUS is a fictional browser-based experience. Network activity, security operations, system metrics, processes, and files are simulated locally; the project does not connect to external hosts or devices.

## Features

- **Interactive terminal** with command history, arrow-key navigation, Tab completion, suggestions, timestamps, and separate terminal sessions.
- **Virtual command environment** featuring system information, file browsing, simulated scans, route analysis, audits, and other local demonstrations.
- **Workstation modules** for the simulated network map, security center, virtual filesystem, process manager, mission control, offline NEXUS AI, operator profile, and settings.
- **Matrix digital rain** rendered with Canvas, with controls for enabling the effect and adjusting its intensity.
- **Boot sequence and operator gate**, including guest access, a skippable startup sequence, and an option to replay it.
- **Interface controls** for color themes, terminal text size, brightness, sound, and background activity.
- **System monitor** with animated, explicitly simulated CPU, memory, traffic, storage, uptime, and process metrics.
- **Responsive layout** designed for desktop and mobile browsers.
- **Local preferences** stored in browser `localStorage` where available. Credentials are not saved.

## Terminal commands

Type `help` in the terminal for the in-app command index. Available command families include:

- **System:** `help`, `clear`, `whoami`, `date`, `time`, `status`, `version`, `banner`, `neofetch`, `reboot`, `about`, `sysinfo`, `uname`, `uptime`
- **Files:** `ls`, `pwd`, `cd`, `cat`, `tree`, `mkdir`, `touch`, `grep`, `find`
- **Simulations:** `scan`, `hack`, `decrypt`, `trace`, `analyze`, `monitor`, `connect`, `disconnect`, `ping`
- **Tools:** `ps`, `top`, `df`, `free`, `netstat`, `ifconfig`, `journalctl`, `man`
- **Interface and extras:** `matrix`, `theme`, `sound`, `fullscreen`, `modules`, `profile`, `missions`, `replayboot`, `fortune`, `coffee`, and easter eggs

All hosts, results, keys, routes, and metrics shown by simulation commands are fictional.

## Project files

- `index.html` — the application interface, styles, and JavaScript logic.
- `styles.css` and `script.js` — additional workspace files; the main NEXUS application is contained in `index.html`.

The project uses standard browser APIs and has no framework or package dependencies. It is intended for static hosting, including Netlify.

## Privacy and safety

- No backend, external API, or real network operation is used by the simulation.
- The virtual filesystem is an in-memory demonstration and is not the visitor's computer filesystem.
- Operator name and interface preferences may be stored locally in the browser. Access keys are not persisted or transmitted.
- Sound is optional and uses the browser's Web Audio API.

## License

No license has been specified. Add a `LICENSE` file before reusing or distributing this project under an open-source license.
