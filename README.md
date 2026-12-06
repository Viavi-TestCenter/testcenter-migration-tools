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
- Produces a `Conversion Summary.html` showing the conversion time and what was converted: object
  counts, devices, stream blocks and protocol details.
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

The initial release supports 18 protocols:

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
4. Wait for "Done". Every run starts with a wait of about 15–45 seconds, because TestCenter's
   automation server has to start up.
5. Load the generated `.xml` in TestCenter, and open `Conversion Summary.html` to see what was
   converted.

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
Conversion Summary.html     what was converted: time, object counts, devices, stream blocks, protocols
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
- **My browser says `TC-MigrateEngine.exe` isn't commonly downloaded (SmartScreen).** The file is new
  and not yet widely downloaded. Choose **Keep** (in Edge: the "..." menu, then **Keep**; if asked
  again, **Show more**, then **Keep anyway**). Compare the SHA-256 with the release notes if you want
  to verify the file (see "Verify your download").
- **The window closes, or a Python traceback appears, when I run the `.exe` with no arguments.** Give
  it the source and the output: `TC-MigrateEngine.exe <source> <out.xml>`, or use
  `Run_TC-MigrateEngine.bat`.
- **`ModuleNotFoundError: No module named 'StcPython'`.** TestCenter must be installed on this
  machine.
- **`.ixncfg` / `.cfg` input is rejected.** IxNetwork must be installed, and it must not already be
  running (it allows only one instance per machine).

### Version history

| Version | Notes |
|---|---|
| 1.0.0 | First release |

IxNetwork and Ixia are trademarks of their respective owners and are used here only to identify the
configurations this tool reads.
