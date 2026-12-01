[![CI](https://github.com/jldeen/keylight-cli/actions/workflows/build-ci.yml/badge.svg)](https://github.com/jldeen/keylight-cli/actions/workflows/build-ci.yml)

# Elgato Keylight CLI

This is a cross platform lightweight CLI tool to simply and easily control your [Elgato Keylights](https://www.elgato.com/key-light) over your local network. Point it at a light by IP address, or let it find every light on the network automatically via mDNS. 

## Work To Be Done

- [X] ~~Support for `on` / `off` toggle arguements.~~ **Added in v0.2.0**
- [X] ~~Add help menu with `-h` flag.~~ **Added in v0.2.0**
- [X] ~~Add status to query for on/off~~ **Added in v0.2.2**
- [X] ~~Support for brightness and temperature via preset arguments, I.E, `low`, `medium`, and `high` or `warm`, `medium`, and `cool`.~~ **Added in v0.3.0**
- [X] ~~Support for brightness by percentage.~~ **Added in v0.3.0**
- [X] ~~Autodiscovery support.~~ **Added in v0.3.0**
- [X] ~~Testing with more than 1 Elgato Keylight.~~ **Tested in v0.3.0**

## Building The App

This app should build with minimal dependencies.  It's been tested with Rust 1.60+ on macOS and 2 Elgato Keylights.

```sh
cargo build --release
sudo cp target/release/keylight /usr/local/bin/keylight
```

## Running The App

There are two ways to target your Elgato Keylights: autodiscovery via mDNS or manual IP address.

### Autodiscovery

Use the `--discover` / `-d` flag to find all Elgato Keylights on your local network and apply the command to each of them:

```sh
# Check the status of all lights on the network
keylight status --discover

# Turn all discovered lights on
keylight on --discover

# Turn all discovered lights off
keylight off --discover

# Wait longer for slow networks (default: 10 seconds)
keylight on --discover --timeout 20
```

How it works:

- Keylights advertise themselves over mDNS (Bonjour/Avahi) as the service `_elg._tcp.local.`. The CLI browses for that service, then talks to each light directly on port 9123 (the same API as with `--elgato-ip`). It prefers the light's IPv4 address.
- Discovery stops when `--timeout` seconds have passed, or 5 seconds after the last new light appeared, whichever comes first. With even one light, a `--discover` call therefore takes **at least ~5 seconds**. If you run the CLI from automation (e.g. the on-air scripts), use a fixed `--elgato-ip` instead.
- mDNS is multicast (UDP 5353) and does not cross subnets or VLANs by default. Your computer must be on the same network segment as the lights, and a firewall must allow mDNS. If no light is found, the CLI prints an error and exits with code 1.
- Lights are handled independently. If one is unreachable the CLI reports it, continues with the others, and exits with code 1 at the end.

### Manual IP address

You can also specify the IP address directly. This skips discovery and is instant:

```sh
keylight status --elgato-ip <ip-address-here>
keylight on --elgato-ip <ip-address-here> --brightness 30 --temperature 200
```

`--discover` and `--elgato-ip` are alternatives, and one of them is required. If you pass both, `--discover` wins.

### Brightness and temperature

`--brightness` and `--temperature` accept numbers or presets:

| Option | Value | Meaning |
| --- | --- | --- |
| `--brightness` | `0`-`100` or `NN%` (e.g. `40%`) | Brightness in percent |
| `--brightness` | `low` / `medium` / `high` | 10 / 50 / 100 |
| `--temperature` | `143`-`344` | Elgato's raw color value (not Kelvin). Higher is warmer. Roughly `1,000,000 / value` Kelvin |
| `--temperature` | `warm` / `medium` / `cool` | 344 (~2900K) / 213 (~4700K) / 143 (~7000K) |

Out-of-range values are rejected with an error before anything is sent.

A plain `on` or `off` **only changes the power state** and keeps the light's current brightness and temperature. Brightness and temperature are only sent when you set them, either with the options above or with the `brightness` / `temperature` environment variables:

```sh
keylight on --elgato-ip <ip>                          # power only
keylight on --elgato-ip <ip> --brightness high        # power + brightness
keylight on --elgato-ip <ip> -b 40% -t warm           # power + brightness + temperature
brightness=15 temperature=235 keylight on -i <ip>     # same, from environment variables
```

### Status

`status` only reads the light's state and never changes it. It prints one block per light, with the light's name when discovered:

```
Elgato Key Light ABCD (192.168.1.50):
  Power:       on
  Brightness:  30%
  Temperature: 200 (~5000K)
```

### Environment variables

Every option except `--discover`, `--timeout` and `--verbose` can come from an environment variable (lowercase name): `brightness`, `temperature`, `elgato_ip` and `number_of_lights`. Command-line options take precedence. Set `LOG_LEVEL` (e.g. `LOG_LEVEL=debug`) or pass `-v` for more logging.

### Full usage

```
keylight v0.3.0
Jessica Deen <jessicadeen@me.com>, Thompson Marzagao <thompson@marzagao.com>
Easy CLI to control Elgato Keylight

USAGE:
    keylight [OPTIONS] <on/off/status>

ARGS:
    <on/off/status>    Toggle light on, off, or query current power state [possible values: off,
                       on, status]

OPTIONS:
    -b, --brightness <brightness>
            Brightness: percentage (0-100) or preset (low, medium, high) [env: brightness=] [default: 20]

    -d, --discover
            Auto-discover Elgato Keylights on the local network via mDNS

    -h, --help
            Print help information

    -i, --elgato-ip <elgato_ip>
            Elgato Keylight IP address [env: elgato_ip=]

    -n, --number-of-lights <number_of_lights>
            Number of Elgato Keylights in use [env: number_of_lights=] [default: 1]

    -t, --temperature <temperature>
            Temperature: value (143-344) or preset (warm, medium, cool) [env: temperature=] [default: 213]

        --timeout <timeout>
            Discovery timeout in seconds [default: 10]

    -v, --verbose
            Log Level

    -V, --version
            Print version information
```

## Scheduling

You can use cron to automatically turn your lights on and off on a schedule. For example, to turn lights on at 8am and off at 7pm on weekdays:

```sh
crontab -e
```

Add the following lines:

```
0 8 * * 1-5 /usr/local/bin/keylight on --discover
0 19 * * 1-5 /usr/local/bin/keylight off --discover
# or, without the discovery delay: ... keylight on --elgato-ip <ip>
```

## Setting up as daemon on macOS

The daemon watches your camera state and automatically turns your Elgato Keylight on/off.

```sh
# clone this repo
# from within root of this repo folder
mkdir -p ~/bin && cp onair.sh ~/bin # makes a bin directory in your user's home folder, copies onair script to that folder

# add your ip address and system username to the plist file
sed -i '' 's/<REPLACE_IP_ADDRESS>/your-elgato-ip-address-here/g' com.keylight.daemon.plist
sed -i '' 's/<REPLACE_USER>/your-username-here/g' com.keylight.daemon.plist

# copy updated plist to launchdaemon folder
cp com.keylight.daemon.plist /Library/LaunchDaemons/com.keylight.daemon.plist

# load/start daemon/plist
sudo launchctl load -w /Library/LaunchDaemons/com.keylight.daemon.plist

# view logs
tail -f /tmp/keylight.stdout #standard out logs
tail -f /tmp/keylight.stderr #standard error logs
```

## Setting up on Windows

`onair.ps1` watches your webcam and runs `keylight.exe on` / `off` automatically. Use Windows PowerShell 5.1 (`powershell.exe`).

```powershell
# try it in a console first (Ctrl+C to stop)
.\onair.ps1 -ElgatoIP "192.168.178.21" -KeylightExe "C:\tools\keylight.exe"

# install as a hidden scheduled task that starts at logon (needs an admin PowerShell)
.\onair.ps1 -Install -ElgatoIP "192.168.178.21" -KeylightExe "C:\tools\keylight.exe"
Start-ScheduledTask -TaskName WebcamKeylightSync
```

Re-running `-Install` replaces the existing `WebcamKeylightSync` task but does not stop an instance that is already running. Run `Stop-ScheduledTask -TaskName WebcamKeylightSync` first.

By default the light is switched on/off **without** changing its brightness or temperature, so it comes on with whatever it had last. To always use fixed values, pass `-Brightness` / `-Temperature` (same values as the CLI, e.g. `-Brightness 40 -Temperature warm`). These are also stored in the scheduled task by `-Install`.

```powershell
.\onair.ps1 -ElgatoIP "192.168.178.21" -Brightness high -Temperature 213
```

#### Using mDNS discovery on Windows

Instead of `-ElgatoIP` you can pass `-Discover`. The script then runs `keylight.exe --discover` and controls every Elgato light it finds (see [Autodiscovery](#autodiscovery) for how discovery works):

```powershell
# try it in a console first
.\onair.ps1 -Discover -KeylightExe "C:\tools\keylight.exe"

# install as a scheduled task using discovery
.\onair.ps1 -Install -Discover -KeylightExe "C:\tools\keylight.exe"
```

Things to know:

- Every on/off waits at least ~5 seconds for discovery, so the light reacts noticeably later than with `-ElgatoIP`. Use a fixed `-ElgatoIP` if you only have one light and want it instant.
- Windows may ask to allow `keylight.exe` through the firewall the first time it runs. Allow it on **private networks**, or the mDNS replies are blocked and no light is found. For the scheduled task, run `keylight.exe status --discover` once in a normal console first, so the prompt shows up where you can answer it.
- Your PC must be on the same network segment as the lights (mDNS does not cross subnets or VLANs). VPN adapters can interfere. Run it from Windows itself, not from WSL, because WSL2's virtual network usually drops mDNS multicast.
- Check `%LOCALAPPDATA%\keylight\onair.log` if nothing happens. A "No Elgato Keylights found" line means discovery failed.

Options: 

- `-ElgatoIP <ip>` or `-Discover` (one of them is required)
- `-Brightness`, `-Temperature` (optional, only sent when given)
- `-NumberOfLights`
- `-PollSeconds` (default 2)
- `-OffDelaySeconds` (default 5)
- `-DeviceName <regex>` (watch only matching cameras, e.g. `Kiyo`)
- `-ExcludeName <regex>` (default: Windows Hello IR sensors)
- `-LogFile` (default `%LOCALAPPDATA%\keylight\onair.log`).
  
Also see `.\onair.ps1 -Help`.

### How the camera is detected

Recent Windows 11 builds (reported on 25H2 after the October 2026 updates and on 26H2) no longer update the `CapabilityAccessManager\ConsentStore` registry values that older versions of this script relied on, so the registry/WMI approach stopped triggering. The script now polls each camera's PnP power state (`DEVPKEY_Device_PowerData`): D0 means streaming, D3 means idle. The light goes off only after the camera has been idle for `-OffDelaySeconds`, because some apps (e.g. Teams) briefly drop to D3 when a call starts.

This was verified on one machine (Windows 11 build 26300) with a Razer Kiyo Pro. The Microsoft side of the change is undocumented as far as I could find. If the light stops reacting, check the log file first.

### Testing on Windows

`tests\windows\Test-OnAir.ps1` is a diagnostic/functional test that uses a stub instead of the real light. It asks you to open and close the Windows Camera app, and writes `tests\windows\out\report.txt` (gitignored).

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\windows\Test-OnAir.ps1
# add -TestTask in an admin prompt to also test the scheduled-task launch; -Skip3 skips the end-to-end stage
```
