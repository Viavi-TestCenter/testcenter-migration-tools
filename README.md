# TestCenter Migration Tools

Tools that help you move existing test scenarios to **VIAVI TestCenter**, so you don't have to rebuild
them by hand. This repository publishes the ready-to-run tools and their documentation. Binaries are
distributed through [Releases](../../releases).

## Tools

| Tool | What it does | Status |
|---|---|---|
| [TestCenter MigrateEngine](#testcenter-migrateengine) | Converts an Ixia IxNetwork test configuration into an equivalent TestCenter configuration (`.xml`) | Available |

---

## TestCenter MigrateEngine

Converts an Ixia **IxNetwork** test configuration into an equivalent TestCenter `.xml` configuration
that you can load directly, so you don't have to rebuild the scenario by hand.

```
your IxNetwork configuration       TestCenter MigrateEngine        TestCenter configuration
 (.json, or native project  )   -->   TC-MigrateEngine.exe   -->   (.xml)
 (file .ixncfg / .cfg       )
```

### Highlights

- Converts ports, emulated devices, protocols and traffic in one step.
- Accepts a native IxNetwork project file directly; no manual export needed.
- Produces a `Conversion Summary.html` that lists every setting that was not converted or only
  approximated, so you know exactly what to review.
- Single executable; no Python installation required.

### Release contents

| File | Description |
|---|---|
| `TC-MigrateEngine.exe` | The converter |
| `Run_TC-MigrateEngine.bat` | Launcher: prompts for the paths, accepts a dragged file, keeps the window open |

Download both files from the latest [Release](../../releases) and keep them **in the same folder**.

### System requirements

| Item | Requirement |
|---|---|
| Operating system | Windows |
| VIAVI TestCenter | Installed on the same machine (the newest installed version is used) |
| IxNetwork | Only for `.ixncfg` / `.cfg` input: installed on the same machine, and not running. Adds a couple of minutes to the run |

### Supported inputs

| Input | Extension | Notes |
|---|---|---|
| IxNetwork configuration exported as JSON | `.json` | Converted directly |
| Native IxNetwork project file | `.ixncfg` (also `.cfg`) | Exported to JSON automatically, then converted |

### Supported protocols

Protocols in ATC 5.68 Version (18 total). The initial release covers these protocols:

| Area | Protocols |
|---|---|
| Foundation & Architecture | Interface Stack, Traffic |
| Routing Protocols | OSPFv2, OSPFv3, ISIS, BGP, EVPN/VXLAN VTEP |
| MPLS & Tunneling | LDP, RSVP-TE, GRE Tunnel, Static Route |
| Monitoring & Timing | BFD, PTP |
| Multicast & Services | IGMP, PIM, MLD, DHCPv4 Server/Client |
| Overlay & Routing Extensions | TRILL |

> **Note:** Protocol coverage is limited by the availability of customer configuration samples.
> Additional protocol support will be addressed in future releases as we receive more real customer
> configurations for reference.

### Quick start

1. Download `TC-MigrateEngine.exe` and `Run_TC-MigrateEngine.bat` and keep them in the same folder.
2. Double-click `Run_TC-MigrateEngine.bat`, or drag your configuration file onto it.
3. If prompted, enter the path to your configuration (`.json`, `.ixncfg` or `.cfg`). Press Enter to
   have the output named automatically next to your source file.
4. Wait for "Done". The first run takes 20–30 seconds longer than later ones, because TestCenter's
   automation server has to start up.
5. Load the generated `.xml` in TestCenter, and open `Conversion Summary.html` to see anything that
   needs manual attention.

Command-line use:

```
TC-MigrateEngine.exe <source> <out.xml>
```

- `<source>` — your IxNetwork configuration (`.json`, `.ixncfg` or `.cfg`).
- `<out.xml>` — where to write the converted TestCenter configuration.

### Output

Next to `<out.xml>` you get:

```
out.xml                     the converted TestCenter configuration
Conversion Summary.html     what was converted, and any settings that need manual attention
logs/run_log.txt            transcript of the run (include it when contacting support)
```

### Verify your download

Compare the SHA-256 of the downloaded file with the value published in the release notes:

```
certutil -hashfile TC-MigrateEngine.exe SHA256
```

### Troubleshooting

- **The window closes immediately when I double-click the `.exe`.** Use `Run_TC-MigrateEngine.bat`
  instead; it keeps the window open and prompts for the paths.
- **"TestCenter not found" or a Python API import error.** TestCenter must be installed on this
  machine.
- **`.ixncfg` / `.cfg` input is rejected.** IxNetwork must be installed, and it must not already be
  running (it allows only one instance per machine).

### Version history

| Version | Notes |
|---|---|
| 1.0.0 | First release |

## Support

For questions, feedback, or to share configurations that did not convert as expected, contact your
VIAVI representative or VIAVI Support.

## License

Copyright © VIAVI Solutions Inc. All rights reserved. The binaries in this repository are provided
for use with VIAVI TestCenter. License terms to be confirmed before public release.

IxNetwork and Ixia are trademarks of their respective owners and are used here only to identify the
configurations this tool reads.
