# Beoplay S3 • Faster resume over 3.5 mm

**Standalone README • S3 Line-In v0.3** · Unofficial macOS beta and Windows preview · Beoplay S3 firmware **9.3.6 only**

**Mac works • Windows untested.** I applied the fix on macOS to three Beoplay S3s. The first also passed a five-minute pause after being unplugged. The portable Mac wrapper has only been tested offline. The Windows version has never run on a Windows PC or a live speaker. Treat it as experimental.

[Download the standalone README](https://raw.githubusercontent.com/nainainai25/Beoplay-S3-Instant-Resume/main/README.md) and save it as `README.md`. On GitHub use **Raw** to get the full file.

**This is the only file you need to share.** Attach the original Markdown file to ChatGPT or Claude and say “Help me use this on my S3. Start with the offline checks.” No ZIP, repository or separate scripts are needed. Save this file on the connected computer as `README.md` too. Use only the section for your platform. The Mac path needs Apple’s Command Line Tools. Windows needs Python, USB packages and compatible drivers.

If your S3 cuts off the first few seconds of a song after you pause it, try this quick check. Play music through the 3.5 mm input, pause for three seconds and resume. Repeat with a 20-second pause. If only the longer pause loses the start of the music, you’re hearing the issue I investigated.

On my first S3, sound returned in **about 0.10 seconds instead of 3.5 seconds** after 15 seconds of silence. The change survived unplugging the speaker. It needs no background app or keep-awake audio. It won’t speed up a cold start.

> **Before you start**  
> This changes two settings in the speaker’s flash memory. Interrupting a write could leave the speaker unusable. Higher sensitivity may keep it awake, increase idle power or affect automatic source switching. Results can vary with the audio source. The original utilities worked on three speakers. Both portable implementations passed offline tests. Neither has completed live end-to-end hardware testing, including restore. Windows driver compatibility is unverified.

## Using ChatGPT or Claude

The full utility is included as readable source at the end of this document. Keep the original Markdown file intact. A PDF, screenshot or partial copy won’t work with the extractor.

An assistant in a regular chat can review the files and guide you through the local terminal. Only an assistant with access to your computer and its USB devices can run the hardware steps for you. A test in a remote workspace cannot confirm anything about your speaker.

### Copy this prompt

```text
I own a Beoplay S3 and want to fix the delay when resuming audio
through the 3.5 mm input. I’ve attached the complete standalone S3 Line-In v0.3 README.

Identify whether I am on Windows or macOS. Read the guide and
the embedded source for my platform. On Windows use only the
PowerShell steps and s3_windows.py. Tell me that Windows is untested.
Automatically check prerequisites and install missing dependencies
from the official sources listed here. Run the platform setup steps
yourself if you have local access. Wait for any OS approval dialogs
and verify each installation before continuing. Keep the USB utility
unprivileged. Use the Windows driver procedure below only for the
verified S3. Never bind a generic driver by vendor and product ID alone.
On macOS use only the Bash steps and the six Mac files.
Use the extraction command exactly as written in the guide on
the original Markdown file. No ZIP or source download is needed.
Review the extracted files and verify the checksum(s) for my platform.
Do not retype, regenerate or guess any missing code.
Tell me whether you can run commands on the computer connected to my
speaker. If you can’t, guide me one step at a time and wait for
the actual output. If the file is truncated, stop and ask for the intact README.

Run the offline test during setup. Then help me run option 1 to check
the speaker and back up its settings. Confirm firmware 9.3.6,
the detected state and the backup location. Stop if a check fails,
the configuration is unfamiliar or more than one S3 is connected.

Explain the risks and wait for my approval before any flash write.
If the state is stock and I approve, use option 2. If it's already
adjusted, skip the write. For staged, explain recovery first.
Use the supplied utility without modifying its checks. Don't
generate a firmware image or issue raw USB commands.

Verify the settings after restart. Help me test a real pause and
a power disconnect. Report separately what the tool verified,
what I heard and anything still untested. Show me how to undo it.
```

## Windows • experimental preview

**Hardware status:** The Windows code has been tested against simulated storage, a simulated USB device and 50 recorded Mac–S3 exchanges. It has not been run on a Windows PC or tested with a live speaker through Windows. Use option 1 first. A successful offline test does not establish driver compatibility.

Use Windows 11 x64. Setup checks for 64-bit Python 3.12. These instructions use PowerShell. This README contains the whole S3 program. Windows also needs standard Python USB packages from PyPI and a compatible service driver. Internet access is needed to install dependencies. Setup may trigger an OS approval prompt. Run the speaker utility as a regular user.

### Automatic Windows setup

Save the original Markdown as **README.md** in a new writable folder. Check that Windows hasn't appended `.txt`. Open that folder in File Explorer and type `powershell` in the address bar. Press Enter. Review the source. Run the next two blocks in the same session. The first finds an existing 64-bit Python 3.12 or requests a per-user installation via [Microsoft WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/install). It leaves other Python versions in place.

```powershell
$ErrorActionPreference = 'Stop'
function Find-S3Python {
    $paths = @()
    if (Get-Command py.exe -ErrorAction SilentlyContinue) {
        try { $paths += @( & py.exe -3.12 -c 'import sys; print(sys.executable)' 2>$null ) } catch { }
    }
    $paths += "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe"
    $paths += "$env:ProgramFiles\Python312\python.exe"
    $paths += @(Get-Command python.exe -All -ErrorAction SilentlyContinue |
        Where-Object { $_.Source -notlike '*\WindowsApps\*' } |
        Select-Object -ExpandProperty Source)
    foreach ($p in $paths) {
        if ($p -and (Test-Path -LiteralPath $p -PathType Leaf)) {
            & $p -c 'import sys,struct,venv; sys.exit(int(sys.version_info[:2] != (3,12) or struct.calcsize(chr(80)) != 8))'
            if ($LASTEXITCODE -eq 0) { return $p }
        }
    }
}
$python = Find-S3Python
if (-not $python) {
    if (-not (Get-Command winget.exe -ErrorAction SilentlyContinue)) {
        throw 'Install Python 3.12 x64 from python.org and repeat setup.'
    }
    winget.exe install --exact --id Python.Python.3.12 --source winget --scope user --architecture x64
    $python = Find-S3Python
    if (-not $python) { throw 'Python 3.12 x64 was not found. Reopen PowerShell and retry.' }
}
& $python --version
```

If the launcher is missing or WinGet fails, use the [official Python installer](https://www.python.org/downloads/windows/) for Python 3.12 x64 and repeat the check. If setup is already complete, use the menu command directly.

### Extract and test on Windows

```powershell
& $python -c "from pathlib import Path; import hashlib; t=Path('README.md').read_text(encoding='utf-8-sig'); x=t.split('\n### File: s3_windows.py\n\n'+chr(96)*3+'python\n'); b=x[1].split('\n'+chr(96)*3+'\n')[0].encode()+bytes([10]); ok=len(x)==2 and '\nEnd of standalone README' in t and hashlib.sha256(b).hexdigest()=='a44b5563333e9d2681563c20ad1b4d78548f197764ca0f03a03faaadb5fba32e'; ok or exit('Missing or damaged source'); Path('s3_windows.py').open('xb').write(b); print('Windows source verified')"
if ($LASTEXITCODE -ne 0) { throw 'Extraction failed. Use a new folder.' }
& $python s3_windows.py test
if ($LASTEXITCODE -ne 0) { throw 'Offline checks failed.' }
```

Expect **Windows source verified** and **Offline checks passed.** The extractor refuses to overwrite an existing file. The digest detects copy errors, not a malicious replacement of both the guide and code. If extraction fails, start with the complete original file in an empty folder.

### Prepare USB access

Use a local virtual environment to keep the USB packages separate from other Python projects. No PowerShell activation script is needed.

```powershell
if (-not (Test-Path .\.s3env\Scripts\python.exe)) {
    & $python -m venv .s3env
    if ($LASTEXITCODE -ne 0) { throw 'Virtual environment creation failed.' }
}
.\.s3env\Scripts\python.exe -m pip --isolated install --index-url https://pypi.org/simple --only-binary=:all: hidapi==0.16.0 pyusb==1.3.1 libusb-package==1.0.30.1 importlib-resources==7.1.0
if ($LASTEXITCODE -ne 0) { throw 'Package installation failed.' }
.\.s3env\Scripts\python.exe -c "import hid, usb.core, libusb_package; print('USB libraries loaded')"
if ($LASTEXITCODE -ne 0) { throw 'USB package check failed.' }
```

Connect **one** powered S3 directly by USB data cable. Pause music, close other speaker utilities and let startup finish. Keep it connected to the same port for the whole run. Never swap units while the program is running. 

Before option 1, run this in the same PowerShell session. It records the normal USB parent’s physical location and rules out an existing CSR device. Keep that session open.

```powershell
function Get-S3Devices($pair) {
    Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like "USB\$pair\*" }
}
function Get-S3Property($device,$key) {
    (Get-PnpDeviceProperty -InstanceId $device.InstanceId -KeyName "DEVPKEY_Device_$key" -ErrorAction Stop).Data
}
$normal = @(Get-S3Devices 'VID_0CD4&PID_5000')
$svc = @(Get-S3Devices 'VID_0A12&PID_0001')
if ($normal.Count -ne 1 -or $svc.Count -ne 0) { throw 'Expected one S3 and no other CSR device.' }
$s3Location = @(Get-S3Property $normal[0] 'LocationPaths')[0]
if (-not $s3Location) { throw 'USB path unavailable.' }
```

Use this command each time you need the menu.

```powershell
.\.s3env\Scripts\python.exe .\s3_windows.py
```

1. Choose **1** to check and back up. This restarts the speaker. Check for firmware **9.3.6**, a dated `Backups` folder with `before.json`, and a return to normal mode. If any step fails, stop. Check the driver notes below.
2. If the state is **stock** and you accept the risks, rerun the menu, choose **2**, then type `save` when prompted. The speaker restarts several times. Wait for **Verified adjusted settings after restart** and check `after.json`. If already **adjusted**, skip writing. If **staged**, the added command is inactive. Restore before retrying.
3. To **restore**, rerun the same menu, choose **3** and type `revert`. Expect verified **stock** or **Already stock**. Restore uses the known original values. It does not import other people's backups.
4. Follow **Verify it with your own source** below. Keep the dated records private and label them per speaker. These are settings records, not full firmware images.

### Windows driver check and installation for the assistant

Windows normally installs the HID driver on connection. The S3 changes identity in service mode. Option 1 tests the actual connection and reads settings without changing flash. **If option 1 succeeds, leave the drivers alone.** Windows may need time for plug-and-play installation on first use.

If option 1 confirmed firmware 9.3.6 and then failed opening service mode, check the new device **while it is still in service mode**. Do not reconnect or change ports between these checks.

```powershell
$svc = @(Get-S3Devices 'VID_0A12&PID_0001')
if ($svc.Count -ne 1 -or -not $s3Location) { throw 'Cannot identify the service device.' }
$d = $svc[0]
if (@(Get-S3Property $d 'LocationPaths')[0] -ne $s3Location -or
    (Get-S3Property $d 'BusReportedDeviceDesc') -ne 'Beoplay S3') {
    throw 'Device identity mismatch. Do not change drivers.'
}
$d | Format-List InstanceId,Status,Class,FriendlyName
Get-S3Property $d 'CompatibleIds'
Get-S3Property $d 'Service'
```

- If the check fails, stop. The service ID `0A12:0001` is shared by unrelated Bluetooth adapters. Never change the normal HID driver, a Bluetooth radio or another device. Do not use broad driver updates or disable signature checks.
- If the service is **WinUSB**, retry option 1 after returning to normal mode. If another driver is already bound, leave it installed and stop. If the device lacks a driver, the Service property may be blank or unavailable.
- **For a verified, driverless S3 only**, if compatible IDs include `USB\MS_COMP_WINUSB`, use Device Manager on that exact instance. Compare **Properties → Details → Device instance path** with the printed instance ID. Use **Update driver → Search automatically for drivers** to install the Windows-matched signed package. An assistant with desktop access should perform these steps and let the owner handle any OS prompts. Otherwise guide the owner. Repeat the checks and require the service to be **WinUSB**. If no matching driver is offered or the compatible ID is missing, stop. A generic USB ID is insufficient to choose a safe replacement.
- If service mode is stuck after the utility and installer exit, disconnect mains and USB for 15 seconds, reconnect and rerun option 1. Require a successful read before using option 2. The Mac workflow is available if Windows cannot bind a compatible service driver.

See [Microsoft’s WinUSB installation guidance](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/winusb-installation). No custom driver is bundled.

Windows references: [HIDAPI Python bindings](https://github.com/trezor/cython-hidapi), [PyUSB](https://github.com/pyusb/pyusb), [libusb-package](https://github.com/pyocd/libusb-package) and [libusb Windows driver notes](https://github.com/libusb/libusb/wiki/Windows).

## macOS • source beta

You’ll need a Mac, a USB **data** cable, stable mains power and a 3.5 mm audio source. The package was built on Apple silicon. Other Mac architectures, speaker models and firmware versions are unverified.

### Extract and test without connecting a speaker

1. Save the original file as `README.md` in a new, writable folder. Review the embedded code first. The block checks for Clang and the SDK and requests [Apple’s Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools) if missing. Complete the installer and rerun the block if prompted.
2. Open Terminal, type `cd ` including the trailing space, drag that **folder** into Terminal and press Return.
3. Paste the entire block below. It creates a new `S3-Line-In` directory, extracts only the six named files, checks their SHA-256 hashes and runs the offline tests. It refuses to overwrite an existing directory. If you already extracted the files successfully, skip to the next section.

```bash
/bin/bash <<'S3_EXTRACT'
set -eu
umask 077
if ! xcode-select -p >/dev/null 2>&1 || ! xcrun --find clang >/dev/null 2>&1 || ! xcrun --show-sdk-path >/dev/null 2>&1; then
    xcode-select --install || echo "Check Software Update for Command Line Tools."
    echo "Finish the Apple installer and rerun this block."
    exit 1
fi
test -f README.md || { echo 'Cannot find README.md in this folder.'; exit 1; }
grep -q "^End of standalone README" README.md || { echo "Incomplete README"; exit 1; }
mkdir S3-Line-In
mkdir S3-Line-In/src
for name in s3.command src/control.c src/service.c src/settings.h src/values.h src/tests.c; do
  /usr/bin/awk -v marker="### File: $name" '
    { sub(/\r$/, "") }
    $0 == marker { found++; next }
    found && !opened && /^[`][`][`](bash|c)$/ { opened=1; next }
    opened && !closed && $0 ~ /^[`][`][`]$/ { closed=1; next }
    opened && !closed { print }
    END { if (found != 1 || !opened || !closed) exit 1 }
  ' README.md > "S3-Line-In/$name"
done
cd S3-Line-In
/usr/bin/shasum -a 256 -c - <<'S3_HASHES'
95378f59f7efc2a58e71f0edd3f02eefc1370d65a50b1021a0c992cbf761980d  s3.command
45b7804af1006153ca2effed41a6a2180d355a88867ec696a42ff058dbadf5ec  src/control.c
ce0563b8c197d8fe4f7bbc392008cceb707b25652e5b098224340fa4489f1461  src/service.c
30cd3dbad6a9c0494fc42b76b8842cac5316ab33a4e7f682044189fffe12c1c3  src/settings.h
3c1aa623574c51354b5c12145950748cecdb534590cd9d8e3e3ff6275e029184  src/values.h
2547fe37568b37f951664c8689aeee63e53a2dbd1bb41e02e3bbe0fdcf7ed8c5  src/tests.c
S3_HASHES
/bin/bash s3.command test
S3_EXTRACT
```

Expect six **OK** lines and **Offline checks passed.** No USB access or administrator privileges are needed for this step. If you see an error, stop. Check that the file is complete and saved as plain Markdown, then retry in a fresh folder. The hashes catch copying errors. They cannot authenticate a file from an untrusted sender.

### Connect and check the speaker

1. In the same Terminal window, run `cd S3-Line-In`. If you reopened Terminal, use the drag-and-drop method above to enter the extracted `S3-Line-In` folder directly.
2. Connect one powered S3 directly to the Mac by USB. Close any speaker updater, pause music and let the S3 finish starting. Keep USB and mains connected until the command finishes. Never swap speakers during a run.
3. Run `bash s3.command` and choose **1**. The check restarts the S3 and saves a dated record under `Backups/` in the extracted folder. Look for **Current state is …** and **Speaker returned to normal mode.**

| State | What to do |
| --- | --- |
| `stock` | The original settings match. To apply the change, run the menu again, choose **2** and type `save`. |
| `adjusted` | The change is already active. Skip the write and test playback. |
| `staged` | The extra command is present but inactive. After an interrupted operation, restore stock before trying again. |
| Unknown or failed check | Stop. Check the cable, firmware and logs. Leave the compatibility checks in place. |

When applying the change, wait for **Verified adjusted settings after restart. You can disconnect USB.** The speaker can restart twice. A successful write alone doesn’t establish that playback improved.

## Verify it with your own source • both platforms

1. Use the same track, volume and cable as before. Pause for 20 seconds, then press Play. Listen for the first word or beat.
2. After the tool has finished, disconnect **both mains and USB** for 15 seconds. Reconnect mains only and let the speaker start up.
3. Play music, pause the player for **five minutes**, then resume. Check that you hear the beginning immediately. Try your usual second source or Bluetooth switching if that matters to you.

For multiple speakers, do one at a time. Label each backup folder yourself. USB port tracking cannot distinguish speakers swapped into the same port.

## Undo or recover on macOS

With the same speaker connected, run `bash s3.command`, choose **3** and type `revert`. Wait for **Verified stock settings after restart** or confirmation that the speaker was already stock. Restore reinstates the supported factory values and removes the extra command. It does not import arbitrary backup files.

If the tool exits with the speaker stuck in service mode, disconnect mains and USB, wait 15 seconds, reconnect and run option 1. Power loss alone won’t undo saved settings. If a check still fails, keep the error message and stop. A factory reset or firmware update may replace the settings.

Each dated folder contains records of the relevant settings, not a full firmware backup. Keep these private. If asking for help, start with the menu option, firmware, state and exact error. Redact personal paths and device identifiers. Share only the original standalone README with others.

## What I found on the original Mac setup

The analogue input appeared to go idle after roughly 13 seconds, separately from the speaker’s overall standby behaviour. I tested a change to the DSP’s apparent signal detection thresholds in RAM, restored the original settings to confirm the delay returned, then saved the change in the user flash store through USB service mode. The speaker still runs stock firmware.

The two values went from **839 and 4717** to **1 and 5**. My working explanation is that residual analogue noise now registers as signal, so the inactivity timer doesn’t expire. The timer itself is unchanged. An especially quiet source may behave differently.

| Speaker | Silence or pause | Time to audible sound |
| --- | --- | --- |
| 1, stock | 15 seconds | 3.54 seconds |
| 1, original settings restored during RAM trial | 15 seconds | 3.70 seconds |
| 1, saved change after unplugging | 5 minutes paused | 0.10 seconds |
| 2, saved change | 15 seconds | 0.08 seconds |
| 3, saved change | 15 seconds | 0.10 seconds |

I measured the delay using a Mac headphone output and microphone in 20 ms windows. Only speaker 1 underwent the full power-loss and five-minute pause test. These results include the Mac’s audio latency.

### For anyone reviewing the code

The Windows version combines the transport, settings, menu and offline checks in `s3_windows.py`. The table below maps the corresponding Mac files.

The tool checks the USB device and firmware, tracks the same port through service mode and checks the active settings against flash with no RAM override. The original configuration has an 11-word key `0x02AD` and no `0x02AE` key in the user flash store (PSI, mask 1).

| File | What to inspect |
| --- | --- |
| `s3.command` | Menu, confirmation, local records and restart checks |
| `src/control.c` | Normal USB mode, firmware and port checks |
| `src/service.c` | Service mode, storage checks and USB operations |
| `src/values.h` | Exact original and adjusted values and allowed writes |
| `src/settings.h` | Stages `0x02AE` before enabling it in `0x02AD`. Restore disables it first. |
| `src/tests.c` | Simulated storage tests, including unexpected settings and partial changes |

Protocol references include the [BlueZ CSR tool](https://github.com/bluez/bluez/blob/5.43/tools/bccmd.c) and the [CSR I2S audio plugin](https://github.com/stephen-kun/csr8670/blob/master/src/lib/csr_i2s_audio_plugin/csr_i2s_audio_plugin.c).

This is an independent project with no affiliation with Bang & Olufsen.


## Embedded macOS source • S3 Line-In v0.3

The Mac extractor reads the six blocks below directly. Keep the headings, fences and code intact. Use the menu above for speaker operations.

### File: s3.command

```bash
#!/bin/bash
set -eu
export PATH=/usr/bin:/bin:/usr/sbin:/sbin
unset S3_PORT S3_BEFORE
umask 077
cd "$(dirname "$0")"
fail(){ echo "$*" >&2; exit 1; }
case "${1:-menu}" in menu|test) ;; *) fail "Use ./s3.command or ./s3.command test";; esac
build=$(mktemp -d "${TMPDIR:-/tmp}/s3.XXXXXXXX")
active=no
finish(){
 set +e
 if [[ $active == yes ]]; then
   "$build/service" return >> "$log" 2>&1
   echo "Check speaker power. If stuck in service mode, disconnect mains and USB, then reconnect."
 fi
 rm -rf "$build"
}
trap finish EXIT
trap 'exit 1' INT TERM HUP
for name in control service tests; do
 xcrun clang -Wall -Wextra -O2 "src/$name.c" -framework CoreFoundation -framework IOKit -o "$build/$name" || fail "Install Apple command line tools with xcode-select --install."
done
"$build/tests" >/dev/null
echo "Offline checks passed."
[[ ${1:-menu} != test ]] || exit 0
echo "S3 Line-In   •   Experimental   •   Firmware 9.3.6"
echo "Connect one S3 by USB. Pause playback. Keep power connected until finished."
echo "1   Check and back up settings only (speaker will restart)"
echo "2   Save higher sensitivity to flash"
echo "3   Restore original sensitivity"
echo "Enter to quit"
read -r choice
case "$choice" in
 1) action=verify;;
 2) action=save; target=adjusted;;
 3) action=revert; target=stock;;
 *) exit 0;;
esac
if [[ $action != verify ]]; then
 echo "Flash writes can affect standby or leave the speaker unusable if interrupted."
 read -r -p "Type $action to continue. " reply
 [[ $reply == "$action" ]] || exit 0
fi
mkdir -p Backups
folder=$(mktemp -d "Backups/$(date +%Y%m%d-%H%M%S)-XXXXXX")
echo "Local records in $PWD/$folder"
log="$folder/session.txt"
status(){ "$build/control" status; }
info=$(status) || fail "Connect exactly one S3 running 9.3.6 using a USB data cable."
export S3_PORT=$(echo "$info" | awk '/^PORT [0-9a-f]+$/{print $2}')
[[ $S3_PORT =~ ^[0-9a-f]{8}$ ]] || fail "Could not identify port."
echo "$info" > "$log"
enter(){
 local now
 now=$(status) || fail "Speaker or firmware changed."
 if echo "$now" | grep -qx 'ASCII: ON'; then "$build/control" press-once >> "$log"; fi
 status | grep -qx 'ASCII: SLEEP' || fail "Sleep not confirmed. Pause audio and let startup finish."
 active=yes
 "$build/control" service >> "$log"
 for i in {1..10}; do
   sleep 1
   if "$build/service" verify > "$folder/$1.txt"; then return 0; fi
   grep -q '^Stopped at check' "$folder/$1.txt" && break
 done
 fail "Could not verify compatible settings. Check the logs. No further writes."
}
leave(){
 "$build/service" return >> "$log" || true
 active=no
 for i in {1..20}; do
   sleep 1
   if status | grep -Eq '^ASCII: (ON|SLEEP)$'; then return 0; fi
 done
 fail "Restart unconfirmed. Disconnect USB and mains, reconnect and run Check."
}
echo "Reading current settings…"
enter before
export S3_BEFORE=$(awk '/^STATE / {print $2}' "$folder/before.txt")
case "$S3_BEFORE" in stock|staged|adjusted) ;; *) fail "No verified backup.";; esac
grep -E '^(PSKEY|STATE)' "$folder/before.txt" > "$folder/backup.txt"
echo "Current state is $S3_BEFORE. Backup saved."
if [[ $action == verify || $S3_BEFORE == "$target" ]]; then
 leave
 echo "No flash changes. Speaker returned to normal mode."
 exit 0
fi
echo "Saving settings. Keep USB and power connected…"
"$build/service" "$action" >> "$log" || fail "Write not confirmed. Check the current settings before proceeding."
leave
sleep 5
echo "Checking flash after restart…"
enter after
leave
grep -qx "STATE $target" "$folder/after.txt" || fail "Post-restart verification failed. Check the logs."
echo "Verified $target settings after restart. You can disconnect USB."
```

### File: src/control.c

```c
#include <CoreFoundation/CoreFoundation.h>
#include <IOKit/hid/IOHIDLib.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

static char response[50];
static bool received;
static void reportCallback(void *ctx, IOReturn result, void *sender, IOHIDReportType type, uint32_t id, uint8_t *report, CFIndex len) {
    (void)ctx; (void)sender; (void)type;
    if (result != kIOReturnSuccess || id != 1 || len < 1) return;
    printf("Input report: id=%u length=%ld\nHex:",id,(long)len);
    for(CFIndex i=0;i<len;i++) printf(" %02x",report[i]);
    puts("");
    CFIndex start=(report[0]==1)?1:0;
    size_t n=(size_t)(len-start); if(n>=sizeof(response)) n=sizeof(response)-1;
    memcpy(response,report+start,n); response[n]='\0';
    printf("ASCII: "); for(size_t i=0;i<n && response[i];i++){unsigned char c=response[i]; putchar(c>=32&&c<=126?c:'.');} puts("");
    received=true; CFRunLoopStop(CFRunLoopGetCurrent());
}
static bool request(IOHIDDeviceRef dev, const char *command, double timeout) {
    received=false; memset(response,0,sizeof(response));
    uint8_t out[49]={1}; size_t n=strlen(command);
    if(n+2>sizeof(out)) return false;
    memcpy(out+1,command,n+1);
    printf("Sending %s\n",command); fflush(stdout);
    IOReturn e=IOHIDDeviceSetReport(dev,kIOHIDReportTypeOutput,1,out,sizeof(out));
    printf("Transport status: 0x%08x\n",(unsigned)e);
    if(e!=kIOReturnSuccess) return false;
    CFRunLoopRunInMode(kCFRunLoopDefaultMode,timeout,false);
    if(!received) puts("No HID response; device may have changed mode or disconnected.");
    return received;
}
int main(int argc,char **argv) {
    bool enable=argc==2 && !strcmp(argv[1],"press-once");
    bool status=argc==2 && !strcmp(argv[1],"status");
    bool pstool=argc==2 && !strcmp(argv[1],"service");
    if(!enable && !status && !pstool)return 1;
    IOHIDManagerRef manager=IOHIDManagerCreate(kCFAllocatorDefault,kIOHIDOptionsTypeNone);
    if(!manager){ puts("Cannot create HID manager"); return 2; }
    int vid=0x0cd4,pid=0x5000,page=0xffa0,usage=1;
    const void *keys[]={CFSTR(kIOHIDVendorIDKey),CFSTR(kIOHIDProductIDKey),CFSTR(kIOHIDPrimaryUsagePageKey),CFSTR(kIOHIDPrimaryUsageKey)};
    CFNumberRef vals[]={CFNumberCreate(NULL,kCFNumberIntType,&vid),CFNumberCreate(NULL,kCFNumberIntType,&pid),CFNumberCreate(NULL,kCFNumberIntType,&page),CFNumberCreate(NULL,kCFNumberIntType,&usage)};
    CFDictionaryRef match=CFDictionaryCreate(NULL,keys,(const void **)vals,4,&kCFTypeDictionaryKeyCallBacks,&kCFTypeDictionaryValueCallBacks);
    IOHIDManagerSetDeviceMatching(manager,match);
    CFSetRef devices=IOHIDManagerCopyDevices(manager);
    CFIndex count=devices?CFSetGetCount(devices):0;
    printf("Exact matching devices: %ld\n",(long)count);
    if(count!=1){ puts("Stopping without sending anything."); return 3; }
    IOHIDDeviceRef dev=NULL; CFSetGetValues(devices,(const void **)&dev);
    int location=0;
    CFNumberRef num=(CFNumberRef)IOHIDDeviceGetProperty(dev,CFSTR(kIOHIDLocationIDKey));
    if(!num||!CFNumberGetValue(num,kCFNumberIntType,&location)||!location)return 7;
    const char *expected=getenv("S3_PORT");
    char port[16]; snprintf(port,sizeof port,"%08x",(unsigned)location);
    if(expected ? strcmp(expected,port)!=0 : !status){puts("USB location mismatch.");return 7;}
    printf("PORT %s\n",port);
    IOReturn e=IOHIDDeviceOpen(dev,kIOHIDOptionsTypeNone);
    printf("IOHIDDeviceOpen: 0x%08x\n",(unsigned)e);
    if(e!=kIOReturnSuccess){ puts("Stopping without sending anything."); return 4; }
    uint8_t input[49]={0}; IOHIDDeviceRegisterInputReportCallback(dev,input,sizeof(input),reportCallback,NULL);
    IOHIDDeviceScheduleWithRunLoop(dev,CFRunLoopGetCurrent(),kCFRunLoopDefaultMode);
    int rc=0;
    if(!request(dev,"get_version",3) || strcmp(response,"9.3.6")) {
        puts("Expected firmware 9.3.6 was not independently confirmed. Stopping."); rc=5;
    } else if(!request(dev,"get_mode",3)) {
        puts("Current mode not confirmed. Stopping without service-mode request.");rc=6;
    } else if(pstool && !strcmp(response,"SLEEP")){request(dev,"pstool_enable",4);
    } else if(enable && !strcmp(response,"ON")) { request(dev,"power_button_press",3);
    }
    IOHIDDeviceUnscheduleFromRunLoop(dev,CFRunLoopGetCurrent(),kCFRunLoopDefaultMode);
    IOHIDDeviceClose(dev,kIOHIDOptionsTypeNone);
    return rc;
}
```

### File: src/service.c

```c
// S3 line-in settings. Based on BlueZ CSR USB transport.
#include <CoreFoundation/CoreFoundation.h>
#include <IOKit/IOKitLib.h>
#include <IOKit/IOCFPlugIn.h>
#include <IOKit/usb/IOUSBLib.h>
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include <stdlib.h>

static const uint16_t VAR_PS=0x7003;
static uint16_t get16(const uint8_t *p){return (uint16_t)p[0]|((uint16_t)p[1]<<8);}
static void put16(uint8_t *p,uint16_t v){p[0]=(uint8_t)v;p[1]=(uint8_t)(v>>8);}
static void dump(const uint8_t *p,size_t n){for(size_t i=0;i<n;i++)printf(" %02x",p[i]);puts("");}
static bool numprop(io_service_t s,CFStringRef name,uint32_t expected){
    CFTypeRef v=IORegistryEntryCreateCFProperty(s,name,kCFAllocatorDefault,0);int32_t n=0;
    bool match=v&&CFGetTypeID(v)==CFNumberGetTypeID()&&CFNumberGetValue(v,kCFNumberSInt32Type,&n)&&(uint32_t)n==expected;
    if(v)CFRelease(v);return match;
}
static bool strprop(io_service_t s,CFStringRef name,CFStringRef expected){
    CFTypeRef v=IORegistryEntryCreateCFProperty(s,name,kCFAllocatorDefault,0);bool match=v&&CFGetTypeID(v)==CFStringGetTypeID()&&CFEqual(v,expected);if(v)CFRelease(v);return match;
}
static uint32_t port;
static io_service_t find_s3(void){
    io_iterator_t it=0;io_service_t chosen=0,s;unsigned count=0;
    kern_return_t e=IOServiceGetMatchingServices(kIOMainPortDefault,IOServiceMatching("IOUSBHostDevice"),&it);
    if(e!=KERN_SUCCESS){printf("USB enumeration error: 0x%08x\n",e);return 0;}
    while((s=IOIteratorNext(it))){
        if(numprop(s,CFSTR("idVendor"),0x0a12)&&numprop(s,CFSTR("idProduct"),1)&&strprop(s,CFSTR("USB Product Name"),CFSTR("Beoplay S3"))){count++;if(!chosen){chosen=s;continue;}}
        IOObjectRelease(s);
    }
    IOObjectRelease(it);printf("Exact matching S3 service devices: %u\n",count);
    if(count!=1 || !numprop(chosen,CFSTR("locationID"),port)){if(chosen)IOObjectRelease(chosen);return 0;}return chosen;
}
static void *get_interface(io_service_t s,CFUUIDRef type,CFUUIDRef iid){
    IOCFPlugInInterface **plugin=NULL;SInt32 score=0;void *result=NULL;
    IOReturn e=IOCreatePlugInInterfaceForService(s,type,kIOCFPlugInInterfaceID,&plugin,&score);
    if(e||!plugin){printf("IOCreatePlugInInterfaceForService: 0x%08x\n",e);return NULL;}
    HRESULT hr=(*plugin)->QueryInterface(plugin,CFUUIDGetUUIDBytes(iid),&result);(*plugin)->Release(plugin);
    if(hr||!result){printf("QueryInterface: 0x%08x\n",(unsigned)hr);return NULL;}return result;
}
// Interrupt endpoints do not accept IOUSB's timeout-bearing ReadPipeTO API.
// Use the asynchronous interrupt API and bound the wait with a run loop.
static struct { bool done; IOReturn result; UInt32 length; uint8_t data[512]; } input;
static void packet_complete(void *refcon, IOReturn result, void *arg0){
    (void)refcon; input.result=result; input.length=(UInt32)(uintptr_t)arg0; input.done=true;
    CFRunLoopStop(CFRunLoopGetCurrent());
}
static IOReturn read_interrupt(IOUSBInterfaceInterface **f,UInt8 pipe,UInt16 packetmax,uint8_t *packet,UInt32 *length){
    if(packetmax>sizeof(input.data))return kIOReturnBadArgument;
    input.done=false;input.result=kIOReturnError;input.length=0;
    IOReturn e=(*f)->ReadPipeAsync(f,pipe,input.data,packetmax,packet_complete,NULL);
    if(e)return e;
    CFRunLoopRunInMode(kCFRunLoopDefaultMode,2.0,false);
    if(!input.done){(*f)->AbortPipe(f,pipe);CFRunLoopRunInMode(kCFRunLoopDefaultMode,0.2,false);return kIOReturnTimeout;}
    if(input.result)return input.result;
    if(input.length>packetmax)return kIOReturnOverrun;
    memcpy(packet,input.data,input.length);*length=input.length;return kIOReturnSuccess;
}
#include "values.h"
static int response_status;
static bool bccmd(IOUSBDeviceInterface **d,IOUSBInterfaceInterface **f,UInt8 pipe,UInt16 packetmax,uint16_t seq,uint16_t var,uint8_t *value,size_t n,bool write,bool expect_reply){
    response_status=-1;
    if(write && !(var==0x500c && n==8 && get16(value+2)==1 && get16(value)==0x2ae) && !(var==VAR_PS && whitelist(value,n)) && !(var==0x683a && n==2 && get16(value)==1 && !expect_reply))return false;
    // HCI vendor command FC00 / channel C2 / BCCMD GETREQ type 0.
    const size_t word_count=5+(n<8?4:(n+1)/2),bytes=word_count*2+4;
    uint8_t command[260]={0}; if(bytes>sizeof(command))return false;
    command[0]=0;command[1]=0xfc;command[2]=(uint8_t)(word_count*2+1);command[3]=0xc2;
    put16(command+4,write?2:0);put16(command+6,(uint16_t)word_count);put16(command+8,seq);put16(command+10,var);
    memcpy(command+14,value,n);
    IOUSBDevRequestTO req={.bmRequestType=0x20,.bRequest=0,.wValue=0,.wIndex=0,.wLength=(uint16_t)bytes,.pData=command,.noDataTimeout=2000,.completionTimeout=2000};
    printf("%s request 0x%04x:",write?"SET":"GET",var);dump(command,bytes);
    IOReturn e=(*d)->DeviceRequestTO(d,&req);printf("Control request: 0x%08x, bytes transferred: %u\n",(unsigned)e,(unsigned)req.wLenDone);
    if(e!=kIOReturnSuccess||req.wLenDone!=bytes)return false;
    if(!expect_reply)return true;
    uint8_t stream[512]={0};size_t used=0;
    for(int attempt=0;attempt<24;attempt++){
        uint8_t packet[512];UInt32 length=packetmax;if(length>sizeof(packet))return false;
        e=read_interrupt(f,pipe,packetmax,packet,&length);
        if(e!=kIOReturnSuccess){printf("Interrupt read: 0x%08x\n",(unsigned)e);return false;}
        if(!length||used+length>sizeof(stream))return false;
        memcpy(stream+used,packet,length);used+=length;
        while(used>=2&&used>=(size_t)stream[1]+2){
            size_t eventlen=stream[1]+2;printf("HCI event:");dump(stream,eventlen);
            if(eventlen>=13&&stream[0]==0xff&&stream[2]==0xc2&&get16(stream+7)==seq&&get16(stream+9)==var){
                uint16_t type=get16(stream+3),words=get16(stream+5),status=get16(stream+11);
                printf("BCCMD response type=0x%04x words=%u status=0x%04x\n",type,words,status);
                response_status=status; if(status||!(type==1||(write&&type==3))||words<5||eventlen<13+n||eventlen<(size_t)words*2+3)return false;
                memcpy(value,stream+13,n);return true;
            }
            memmove(stream,stream+eventlen,used-eventlen);used-=eventlen;
        }
    }
    puts("No matching BCCMD response.");return false;
}
static bool getps(IOUSBDeviceInterface **d,IOUSBInterfaceInterface **f,UInt8 pipe,UInt16 max,uint16_t seq,uint16_t key,uint16_t store,unsigned words,uint16_t *returned){
    uint8_t value[70]={0};if(words>32)return false;
    put16(value,key);put16(value+2,words);put16(value+4,store);
    if(!bccmd(d,f,pipe,max,seq,VAR_PS,value,6+words*2,false,true))return false;
    if(get16(value)!=key||get16(value+2)!=words)return false;
    printf("PSKEY 0x%04x store 0x%04x =",key,store);
    for(unsigned i=0;i<words;i++){returned[i]=get16(value+6+2*i);printf(" %04x",returned[i]);}puts("");return true;
}
static bool equal_words(const uint16_t *a,const uint16_t *b,size_t count){for(size_t i=0;i<count;i++)if(a[i]!=b[i])return false;return true;}

#define USB d,f,pipe,packetmax
#define READ(k,m,n) getps(USB,seq++,k,m,n,live)
#define SAME(a) equal_words(a,live,sizeof(a)/2)
#define MATCH(k,m,a) (READ(k,m,sizeof(a)/2)&&SAME(a))
#define REQUIRE(test) do {if(!(test)){printf("Stopped at check %d\n",__LINE__);goto done;}}while(0)
#define CLEAR(k,m) do {uint8_t v[8]={0};put16(v,k);put16(v+2,m);REQUIRE(bccmd(USB,seq++,0x500c,v,8,true,true));}while(0)
#define SAVE(k,a) do {uint8_t v[32]={0};put16(v,k);put16(v+2,sizeof(a)/2);put16(v+4,1);memcpy(v+6,a,sizeof(a));REQUIRE(bccmd(USB,seq++,VAR_PS,v,6+sizeof(a),true,true));REQUIRE(MATCH(k,1,a));}while(0)
int main(int argc,char **argv){
    if(argc!=2 || (strcmp(argv[1],"save") && strcmp(argv[1],"revert") && strcmp(argv[1],"verify") && strcmp(argv[1],"return")))return 1;
    const char *id=getenv("S3_PORT");char *end=NULL;
    if(!id||strlen(id)!=8||!(port=strtoul(id,&end,16))||*end)return 1;
    io_service_t s=find_s3();if(!s){puts("No uniquely identified service-mode S3. No request sent.");return 1;}
    IOUSBDeviceInterface **d=get_interface(s,kIOUSBDeviceUserClientTypeID,kIOUSBDeviceInterfaceID942);IOObjectRelease(s);if(!d)return 2;
    IOUSBInterfaceInterface **f=NULL;CFRunLoopSourceRef source=NULL;bool dopen=false,fopen=false;int rc=3;IOReturn e;
    e=(*d)->USBDeviceOpen(d);printf("USBDeviceOpen (non-seizing): 0x%08x\n",(unsigned)e);if(e)goto done;dopen=true;
    UInt8 configuration=0;e=(*d)->GetConfiguration(d,&configuration);printf("Configuration: %u, status=0x%08x\n",configuration,(unsigned)e);if(e)goto done;
    if(configuration==0){IOUSBConfigurationDescriptorPtr descriptor=NULL;e=(*d)->GetConfigurationDescriptorPtr(d,0,&descriptor);
        if(e||!descriptor||descriptor->bConfigurationValue!=1){puts("Unexpected configuration descriptor. Stopping.");goto done;}
        // Normal USB enumeration/configuration only, not a firmware or PS write.
        e=(*d)->SetConfiguration(d,1);printf("Select USB configuration 1: 0x%08x\n",(unsigned)e);if(e)goto done;
    }else if(configuration!=1){puts("Unexpected USB configuration. Stopping.");goto done;}
    IOUSBFindInterfaceRequest match={kIOUSBFindInterfaceDontCare,kIOUSBFindInterfaceDontCare,kIOUSBFindInterfaceDontCare,kIOUSBFindInterfaceDontCare};
    io_iterator_t it=0;e=(*d)->CreateInterfaceIterator(d,&match,&it);if(e){printf("Interface iterator: 0x%08x\n",(unsigned)e);goto done;}
    io_service_t is;
    while((is=IOIteratorNext(it))){IOUSBInterfaceInterface **candidate=get_interface(is,kIOUSBInterfaceUserClientTypeID,kIOUSBInterfaceInterfaceID942);IOObjectRelease(is);if(!candidate)continue;
        UInt8 number=255,cls=0,sub=0,proto=0;(*candidate)->GetInterfaceNumber(candidate,&number);(*candidate)->GetInterfaceClass(candidate,&cls);(*candidate)->GetInterfaceSubClass(candidate,&sub);(*candidate)->GetInterfaceProtocol(candidate,&proto);
        printf("Interface %u: class=%02x subclass=%02x protocol=%02x\n",number,cls,sub,proto);
        if(number==0&&cls==0xe0&&sub==1&&proto==1){f=candidate;break;}(*candidate)->Release(candidate);
    }IOObjectRelease(it);if(!f){puts("Expected Bluetooth HCI interface 0 not found. Stopping.");goto done;}
    e=(*f)->USBInterfaceOpen(f);printf("USBInterfaceOpen (non-seizing): 0x%08x\n",(unsigned)e);if(e)goto done;fopen=true;
    e=(*f)->CreateInterfaceAsyncEventSource(f,&source);printf("Async event source: 0x%08x\n",(unsigned)e);if(e||!source)goto done;
    CFRunLoopAddSource(CFRunLoopGetCurrent(),source,kCFRunLoopDefaultMode);
    UInt8 epcount=0,pipe=0;UInt16 packetmax=0;if((*f)->GetNumEndpoints(f,&epcount))goto done;
    for(UInt8 p=1;p<=epcount;p++){UInt8 direction,num,type,interval;UInt16 max;
        if((*f)->GetPipeProperties(f,p,&direction,&num,&type,&max,&interval))continue;
        printf("Endpoint %u: direction=%u number=%u type=%u maxpacket=%u\n",p,direction,num,type,max);
        if(direction==kUSBIn&&num==1&&type==kUSBInterrupt){pipe=p;packetmax=max;}
    }
    if(!pipe||!packetmax){puts("Expected HCI interrupt endpoint 0x81 not found. Stopping.");goto done;}
    uint16_t live[32]={0},initial[1]={0};
    if(!getps(d,f,pipe,packetmax,0x8402,0x03cd,0,1,initial)||initial[0]!=1)goto done;
    uint8_t currentmode[2]={0};
    if(!bccmd(d,f,pipe,packetmax,0x8403,0x683a,currentmode,2,false,true)||get16(currentmode)!=6)goto done;

    if(!strcmp(argv[1],"return")){
        uint8_t normal[2]={1,0};
        rc=bccmd(USB,0x8407,0x683a,normal,2,true,false)?0:1;
        goto done;
    }
    uint16_t seq=0x8800;uint8_t memory[8]={1};
    REQUIRE(bccmd(USB,seq++,0x3012,memory,8,false,true)&&get16(memory)==1&&get16(memory+2)==0);
    // Confirm actual key lengths before comparing fixed-size payloads.
    for(int k=0x2ad;k<=0x2ae;k++){
        uint8_t size[8]={0};
        put16(size,k);put16(size+2,1);
        bool exists=bccmd(USB,seq++,0x3006,size,8,false,true);
        if(k==0x2ae&&!exists&&response_status==8)continue;
        REQUIRE(exists&&get16(size)==k&&get16(size+2)==(k==0x2ad?11:13));
    }
#include "settings.h"
done:
    if(source){CFRunLoopRemoveSource(CFRunLoopGetCurrent(),source,kCFRunLoopDefaultMode);CFRelease(source);}
    if(fopen)(*f)->USBInterfaceClose(f);if(f)(*f)->Release(f);if(dopen)(*d)->USBDeviceClose(d);(*d)->Release(d);return rc;
}
```

### File: src/settings.h

```c
    REQUIRE(!READ(0x2ad,8,11)&&response_status==8);
    REQUIRE(!READ(0x2ae,8,13)&&response_status==8);
    REQUIRE(READ(0x2ad,1,11));
    bool original=SAME(factory); REQUIRE(original||SAME(trial));
    bool present=READ(0x2ae,1,13);
    REQUIRE(present ? SAME(data) : (response_status==8 && original));
    if(original){REQUIRE(MATCH(0x2ad,0,factory));}
    else {REQUIRE(MATCH(0x2ad,0,trial));}
    if(present){REQUIRE(MATCH(0x2ae,0,data));}
    else {REQUIRE(!READ(0x2ae,0,13)&&response_status==8);}
    const char *state=original?(present?"staged":"stock"):"adjusted";
    if(!strcmp(argv[1],"verify")){
        printf("STATE %s\n",state);rc=0;goto done;
    }
    REQUIRE(getenv("S3_BEFORE") && !strcmp(getenv("S3_BEFORE"),state));
    if(!strcmp(argv[1],"save")){
        if(!present){SAVE(0x2ae,data);}
        if(original){SAVE(0x2ad,trial);}
    }else if(!strcmp(argv[1],"revert")){
        if(!original){SAVE(0x2ad,factory);}
        REQUIRE(MATCH(0x2ad,0,factory));
        if(present){CLEAR(0x2ae,1);}
        REQUIRE(!READ(0x2ae,1,13)&&response_status==8);
        puts("Stock flash verified");rc=0;goto done;
    }
    REQUIRE(MATCH(0x2ad,1,trial)&&MATCH(0x2ae,1,data));
    REQUIRE(MATCH(0x2ad,0,trial)&&MATCH(0x2ae,0,data));
    puts("Adjusted flash verified");rc=0;
```

### File: src/values.h

```c
static const uint16_t factory[]={0,0x118,0,0,0,16,128,0,44100,44100,256};
static const uint16_t trial[]={0,0x118,0x0d01,0,0,16,128,0,44100,44100,256};
static const uint16_t data[]={11,0,0x70,0,80,0,0,0,1,0,0,0,5};
static bool whitelist(uint8_t *p,size_t n){
    if(n<6 || get16(p+4)!=1)return false;
    if(get16(p)==0x2ad && n==28 && get16(p+2)==11)
       return !memcmp(p+6,factory,22)||!memcmp(p+6,trial,22);
    return get16(p)==0x2ae && n==32 && get16(p+2)==13 && !memcmp(p+6,data,26);
}
```

### File: src/tests.c

```c
// No USB calls. Exercise the same decision logic with simulated storage.
#include <assert.h>
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <stdlib.h>
#include <string.h>
static uint16_t get16(const uint8_t *p){return p[0]|(p[1]<<8);}
#include "values.h"
static int response_status, writes;
static bool ram, glitch, mismatch;
static const uint16_t *config=factory,*packet=NULL,*live;
static bool fetch(int key,int store){
    live=key==0x2ad?config:packet;
    if(store==8&&!ram)live=NULL;
    if(!store&&mismatch)live=NULL;
    response_status=live?0:8;
    if(glitch){response_status=-1;return false;}
    return live!=NULL;
}
#define REQUIRE(x) do{if(!(x))goto done;}while(0)
#define READ(k,m,n) fetch(k,m)
#define SAME(a) (!memcmp(live,a,sizeof(a)))
#define MATCH(k,m,a) (fetch(k,m)&&SAME(a))
#define SAVE(k,a) do{if(k==0x2ad){assert(a==factory||packet==data);config=a;}else packet=a;writes++;}while(0)
#define CLEAR(k,m) do{assert(config==factory);packet=NULL;writes++;}while(0)
static int run(const char *operation,const char *prior){
    const char *argv[]={"test",operation};int rc=1;writes=0;
    setenv("S3_BEFORE",prior,1);
#include "settings.h"
done:return rc;
}
int main(void){
    uint8_t request[32]={0xae,2,13,0,1,0};
    memcpy(request+6,data,26); assert(whitelist(request,32));
    request[6]^=1;assert(!whitelist(request,32));
    assert(!run("verify","")&&!writes);
    assert(run("save","adjusted")&&!writes);
    ram=true;assert(run("save","stock")&&!writes);ram=false;
    glitch=true;assert(run("save","stock")&&!writes);glitch=false;
    mismatch=true;assert(run("save","stock")&&!writes);mismatch=false;
    uint16_t unknown[13]={7};
    config=unknown;assert(run("save","stock")&&!writes);config=factory;
    packet=unknown;assert(run("save","stock")&&!writes);packet=NULL;
    assert(!run("save","stock")&&writes==2&&packet==data&&config==trial);
    assert(!run("save","adjusted")&&!writes);
    assert(!run("revert","adjusted")&&writes==2&&!packet&&config==factory);
    packet=data;assert(!run("save","staged")&&writes==1);
    config=factory;assert(!run("revert","staged")&&writes==1);
    config=trial;assert(run("save","adjusted")&&!writes);
    return 0;
}
```

## Embedded Windows source • S3 Line-In v0.3

The Windows extractor reads only the following block.

### File: s3_windows.py

```python
"""S3 Line-In Windows preview. Python 3.11+. Offline tests need no USB packages."""
import json, os, struct, sys, time
from pathlib import Path
from contextlib import contextmanager
from datetime import datetime

A, B = 0x2AD, 0x2AE
STOCK = (0, 0x118, 0, 0, 0, 16, 128, 0, 44100, 44100, 256)
ON = STOCK[:2] + (0x0D01,) + STOCK[3:]
DATA = (11, 0, 0x70, 0, 80, 0, 0, 0, 1, 0, 0, 0, 5)
NORMAL, SERVICE = (0x0cd4, 0x5000), (0x0a12, 1)
def check(ok, why):
    if not ok:
        raise RuntimeError(why)

def send(dev, seq, var, args, write=False):
    if write:
        check((var, args) in (
            (0x7003, (A,11,1)+STOCK), (0x7003, (A,11,1)+ON),
            (0x7003, (B,13,1)+DATA), (0x500c,(B,1,0,0)), (0x683a,(1,))),
            "Refusing unsupported write")
    args = args + (0,)*max(0,4-len(args))
    words = 5 + len(args)
    packet = struct.pack("<4B5H",0,252,words*2+1,194,2 if write else 0,words,seq,var,0)
    packet += struct.pack("<%dH"%len(args),*args)
    check(dev.ctrl_transfer(0x20,0,0,0,packet,timeout=2500)==len(packet),"Short USB transfer")
    if write and var==0x683a:
        return
    buf = bytearray()
    for _ in range(24):
        buf.extend(dev.read(0x81,16,timeout=2500))
        while len(buf)>=2 and len(buf)>=buf[1]+2:
            n=buf[1]+2
            event=bytes(buf[:n])
            del buf[:n]
            if n<13 or event[0]!=255 or event[2]!=194:
                continue
            kind,count,number,key,status=struct.unpack_from("<5H",event,3)
            if (number,key)!=(seq,var):
                continue
            check(kind in ((1,3) if write else (1,)) and count==words and n==3+2*words,
                  "Unexpected response format")
            result=struct.unpack_from("<%dH"%len(args),event,13)
            if status==8 and not write and var in (0x7003,0x3006):
                check(result[:2]==args[:2],"Unexpected missing-key reply")
                return None
            check(status==0,"Device returned status %d"%status)
            return result
    raise RuntimeError("No matching response")

class Store:
    def __init__(self,dev):
        self.dev,self.seq=dev,0x8400
    def call(self,var,args,write=False):
        self.seq+=1
        return send(self.dev,self.seq,var,args,write)
    def get(self,k,m,n):
        head=(k,n,m)
        r=self.call(0x7003,head+(0,)*n)
        if r is None: return None
        check(r[:3]==head,"Wrong key, length or store")
        return r[3:3+n]
    def size(self,k):
        r=self.call(0x3006,(k,1))
        if r is None: return None
        check(r[0]==k,"Unexpected size response")
        return r[1]
    def put(self,k,v):
        if v is None:
            check(k==B,"Unexpected deletion")
            self.call(0x500c,(B,1,0,0),True)
        else:
            self.call(0x7003,(k,len(v),1)+v,True)
        check(self.get(k,1,11 if k==A else 13)==v,"Flash readback failed")

def inspect(s):
    check(s.get(A,8,11) is None and s.get(B,8,13) is None,"RAM override present")
    a,b=s.get(A,1,11),s.get(B,1,13)
    check(s.size(A)==11 and s.size(B)==(None if b is None else 13),"Unexpected lengths")
    check((a,b)==(s.get(A,0,11),s.get(B,0,13)),"Active and flash values differ")
    state={(STOCK,None):"stock",(STOCK,DATA):"staged",(ON,DATA):"adjusted"}.get((a,b))
    check(state,"Unknown configuration")
    return dict(state=state,key02AD=a,key02AE=b)

def change(s,before,target):
    check(inspect(s)==before,"State changed since backup")
    if target=="adjusted":
        check(before["state"]=="stock","Restore staged settings first")
        s.put(B,DATA)
        s.put(A,ON)
    elif target=="stock":
        if before["state"]=="adjusted": s.put(A,STOCK)
        check(s.get(A,0,11)==STOCK,"Startup command still active")
        s.put(B,None)
    else:
        raise RuntimeError("Unknown target")
    check(inspect(s)["state"]==target,"Final settings mismatch")

def locate(ids,port=None,wait=0):
    end=time.monotonic()+wait
    while True:
        found=list(libusb_package.find(find_all=True,idVendor=ids[0],idProduct=ids[1]))
        if found or time.monotonic()>=end: break
        time.sleep(.5)
    check(len(found)==1,"Expected one USB device %04x:%04x. Check connection or driver."%ids)
    d=found[0]
    path=(d.bus,tuple(d.port_numbers or ()))
    check(path[0] is not None and path[1] and all(path[1]),"USB port path unavailable")
    check(port is None or port==path,"Physical USB port changed")
    return d,path

def normal(port=None,enter=False,pressed=False):
    _,port=locate(NORMAL,port,20 if port else 0)
    rows=[r for r in hid.enumerate(*NORMAL) if r.get("usage_page")==0xffa0 and r.get("usage")==1]
    check(len(rows)==1,"Expected exactly one S3 control interface")
    h=hid.device()
    h.open_path(rows[0]["path"])
    try:
        def msg(text,reply=True):
            report=(b"\x01"+text.encode("ascii")).ljust(49,b"\0")
            check(h.write(report)==49,"HID write failed")
            if reply:
                raw=bytes(h.read(49,3000))
                check(len(raw)==49 and raw[0]==1,"Unexpected HID response")
                return raw[1:].split(b"\0")[0].decode("ascii")
        check(msg("get_version")=="9.3.6","Requires S3 firmware 9.3.6")
        mode=msg("get_mode")
        check(mode in ("ON","SLEEP"),"Unexpected power state")
        print("Firmware 9.3.6, mode",mode,"USB path",port)
        if enter:
            if mode=="ON":
                check(not pressed,"Pause audio and wait for startup")
                msg("power_button_press",False)
                time.sleep(3)
                # Reopen below to discard any pending button acknowledgement.
            else:
                msg("pstool_enable",False)
    finally:
        h.close()
    if enter and mode=="ON":
        return normal(port,True,True)
    return port,mode

@contextmanager
def session(port):
    check(not list(libusb_package.find(find_all=True,idVendor=SERVICE[0],idProduct=1)),
          "Another CSR device present. Do not change its driver.")
    normal(port,True)
    time.sleep(3)
    d,_=locate(SERVICE,port,20)
    ready=False
    try:
        check(d.product=="Beoplay S3","Service USB product mismatch")
        cfg=d.get_active_configuration()
        it=cfg[(0,0)]
        check(cfg.bConfigurationValue==1 and
              (it.bInterfaceClass,it.bInterfaceSubClass,it.bInterfaceProtocol)==(224,1,1)
              and any(ep.bEndpointAddress==129 and ep.bmAttributes&3==3 and
                      ep.wMaxPacketSize==16 for ep in it),"Unexpected service interface")
        usb.util.claim_interface(d,0)
        s=Store(d)
        check(s.get(0x03cd,0,1)==(1,) and s.call(0x683a,(0,))[0]==6,"Wrong boot mode")
        ready=True
        check(s.call(0x3012,(1,))[:2]==(1,0),"Unexpected storage type")
        yield s
    finally:
        if ready:
            try: s.call(0x683a,(1,),True)
            except usb.core.USBError: pass  # A restart can disconnect immediately.
        usb.util.dispose_resources(d)
        if ready:
            time.sleep(6)
            normal(port)

def record(path,info,port):
    raw=(json.dumps(dict(info,firmware="9.3.6",port=port),indent=2)+"\n").encode()
    with path.open("xb") as f:
        f.write(raw)
        f.flush()
        os.fsync(f.fileno())
    check(path.read_bytes()==raw,"Backup failed")
    print(path,info["state"])

def run():
    print("1 Check and back up   2 Apply   3 Restore   Enter Quit")
    choice=input("Choice > ").strip()
    if choice not in ("1","2","3"): return
    port,_=normal()
    folder=Path(__file__).resolve().parent/"Backups"/datetime.now().strftime("%Y%m%d-%H%M%S-%f")
    folder.mkdir(parents=True)
    with session(port) as s:
        before=inspect(s)
        record(folder/"before.json",before,port)
    if choice=="1": return
    target="adjusted" if choice=="2" else "stock"
    if target==before["state"]:
        print("Already",target)
        return
    check(target=="stock" or before["state"]=="stock","Restore staged settings first")
    word="save" if choice=="2" else "revert"
    print("A flash write can affect standby or disable the speaker if interrupted.")
    if input("Keep power connected. Type "+word+" to proceed > ")!=word: return
    with session(port) as s:
        change(s,before,target)
    with session(port) as s:
        after=inspect(s)
        record(folder/"after.json",after,port)
        check(after["state"]==target,"Restart verification failed")
    print("Verified",target,"settings after restart. USB may be disconnected.")

def test():
    class Fake:
        def __init__(self):
            self.values={A:STOCK,B:None}
            self.history=[]
        def size(self,k): return len(self.values[k]) if self.values[k] else None
        def get(self,k,m,n): return None if m==8 else self.values[k]
        def put(self,k,v):
            self.history.append(k)
            self.values[k]=v
    f=Fake()
    original=inspect(f)
    change(f,original,"adjusted")
    change(f,inspect(f),"stock")
    check(f.history==[B,A,A,B] and original==inspect(f),"Ordering test failed")
    f.values[B]=DATA
    check(inspect(f)["state"]=="staged","Staged test failed")
    change(f,inspect(f),"stock")
    f.values[A]=(0,)*11
    try: inspect(f)
    except RuntimeError: pass
    else: raise RuntimeError("Unknown settings accepted")
    class Trace:
        def ctrl_transfer(self,t,r,v,i,packet,timeout):
            expected=bytes.fromhex("00 fc 13 c2 00 00 09 00 02 84 03 70 00 00 cd 03 01 00 00 00 00 00")
            check(packet==expected,"Request bytes differ")
            self.buf=bytes.fromhex("ff 13 c2 01 00 09 00 02 84 03 70 00 00 cd 03 01 00 00 00 01 00")
            return len(packet)
        def read(self,ep,n,timeout):
            chunk,self.buf=self.buf[:n],self.buf[n:]
            return chunk
    check(send(Trace(),0x8402,0x7003,(0x3cd,1,0,0))==(0x3cd,1,0,1),"Packet test failed")
    print("Offline checks passed.")

if __name__=="__main__":
    try:
        test()
        if sys.argv[1:]==["test"]: sys.exit(0)
        check(sys.platform=="win32" and len(sys.argv)==1,"Use Windows for the hardware menu")
        import hid, libusb_package, usb.core, usb.util
        run()
    except (Exception,KeyboardInterrupt) as e:
        print("Stopped.",type(e).__name__,str(e))
        print("No further writes. If stuck in service mode after exit, unplug both USB and mains.")
        print("Check the driver and use option 1 to check settings before proceeding.")
        sys.exit(1)
```

End of standalone README • 6 Mac files and 1 Windows file included.
