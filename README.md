<p align="center">
  <img src="banner.svg" alt="Hotd0g Files" width="100%">
</p>

## iOS sandbox research & file-system tooling

I study how apps on iOS reach outside their own sandbox and turn that into
small, usable tools. My main project is **Hotd0g Files** — a file browser, app
data manager and cache cleaner for iOS 15 to 27.

No jailbreak, no kernel exploit: it works through `hotd0g` and `worse_query`,
two userspace sandbox escapes that hand the app a grant to read app containers.

### Project

| Repo | What it does |
| --- | --- |
| **[hotd0g-files](https://github.com/joranemla/hotd0g-files)** | File browser, app data manager and cache cleaner for iOS 15–27. `hotd0g` on iOS 15–18 and 27.3+, `worse_query` on iOS 26–27. Objective-C, GPL-3.0. |

### Focus

- **Sandbox escapes** — `hotd0g`, `worse_query`: how an unjailbroken app gets a
  container grant, and which paths that grant actually covers on each release.
- **App containers** — LaunchServices database, app groups, extension data,
  internal daemons, App Store icons.
- **File tooling** — hex and text editors, plist and SQLite viewers, a local
  web server that serves the device's files over the LAN.
- **The kernel side of iOS research** — DarkSword and the kernel exploit line
  (iOS 26.0.1 and below) as the complementary approach: kernel access vs.
  userspace-only sandbox access.

### Stack

```text
Objective-C · Swift · UIKit / SwiftUI · SQLite · plist · WebKit / NSWebServer
```

### Notes

Everything here is for research and for managing your own device. There is no
kernel exploit in this project and no jailbreak is required.
