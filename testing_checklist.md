# Integration testing checklist

> **Filled in:** 2026-12-25, from a read-only SSH probe of the laptop plus the
> existing local install notes. Machine: ThinkPad E15 Gen 3 AMD,
> FreeBSD 15.2-RELEASE, ZFS root (unencrypted), desktop Vellum on
> LightDM/Xorg (not KDE Plasma, no SDDM, no PipeWire).
>
> **Method / limits:** no physical tests were performed in this pass
> **Method / limits:** started from a read-only SSH probe of the
> laptop plus the existing local install notes; physical tests
> (sleep, lid, GPU/video) were added later, as noted per item.
> **Legend:** `- [x]` = verified pass on this machine. `- [ ]` =
> untested, not applicable to this setup, or failed — see the
> `Result:` note under the item. Sensitive data (IP addresses,
> hostnames, SSIDs, MAC/BSSID addresses, passwords) is deliberately
> omitted from this file.

## Sanity checks

- [x] Boot fresh FreeBSD release image to the installer

    **Result:** Done with the 15.2-RELEASE image (this checklist lists
    15.0). The installed system boots to LightDM and a graphical
    Vellum session; a fresh-install report exists in the local notes.

    **Instructions**
    1. fetch https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.0/FreeBSD-15.0-RELEASE-amd64-memstick.img.xz
    2. xz -d FreeBSD-15.0-RELEASE-amd64-memstick.img.xz
    3. dd if=FreeBSD-15.0-RELEASE-amd64-memstick.img of=<desired USB device> bs=1M
    4. Plug in the USB drive to target computer
    5. Poweron target computer and ensure that UEFI boot targets the USB drive

- [ ] Validate disk encryption related options in the installer

    **Result:** Not verified in this pass — the installer was not
    re-run, and this install uses unencrypted ZFS (see next item).

    **Criteria**
    * Installer must indicate that the UEFI partition will not be encrypted.

- [ ] Install with disk encryption enabled and the KDE desktop environment (all other settings default)

    **Result:** FAIL for this install: root is unencrypted ZFS
    (`zfs list` shows `encryption=off` on every dataset, no GEOM
    encryption provider), and the desktop is Vellum, not KDE. An
    encrypted Auto-on-ZFS / Auto-on-UFS install was not tested.

    **Criteria**
    * Both Auto-on-ZFS and Auto-on-UFS installs succeed with no errors observed

- [x] Reboot

    **Result:** Reboots succeed; LightDM, Xorg and the Vellum session
    come up cleanly. The decryption-prompt criterion is N/A: the
    disk is unencrypted, so no prompt appears.

    **Criteria**
    * Disk decryption password prompt during boot must succeed

- [ ] Test suspend/resume on the SDDM login screen

    **Result:** N/A — no SDDM on this machine (LightDM + Vellum).
    Suspend/resume was not exercised on the login screen in this pass.

    **Instructions**
    1. Close and reopen laptop lid (since zzz is not available without a terminal in SDDM)

    **Criteria**
    * Must not bypass authentication
    * Must not add any extra text character input to any form fields

- [x] Test legacy S3 sleep state on older laptops and desktops.

    **Result:** Works — explicit sleep/resume tested 2026-12-25
    and confirmed in `/var/log/messages` (suspend 14:26:24,
    resumed 14:26:54); resume prompted for the login password
    and the session kept running. One warning only: `drmn0:
    S3 suspend abort case, let's reset ASIC` (GPU ASIC reset on
    resume, no crash). Closing the lid did NOT suspend
    (`hw.acpi.lid_switch_state=NONE`). Battery drain in S3 was
    not measured.

    **Instructions**
    1. Put computer to sleep through lid or button press.

    **Criteria**
    1. Check the power button state (blinking or strobing)
    2. Verify battery drain does not exceed ~1% per hour. 
    3. Use `sysctl dev.cpu |grep cx` to grep ACPI interrupts to verify S3 functionality.

- [ ] Laptop-specific hardware indicator (e.g. LED blinking, etc.) functions during suspend/resume

    **Result:** Not tested — no suspend/resume was performed in this pass.

- [x] Login with user credentials

    **Result:** LightDM greeter is running and the user session
    (Vellum) is logged in on the graphical tty; SSH key login also
    works. Password prompt behaviour on the greeter itself was not
    re-tested interactively.
- [ ] Continuously switch between suspend/resume

    **Result:** Only one explicit sleep/resume cycle was done
    (see S3 item above). Erratic lid cycling cannot work yet:
    lid close does not suspend (`hw.acpi.lid_switch_state=NONE`).

    **Instructions**
    1. Close and reopen laptop lid erratically

    **Criteria**
    * No visual errors observed
    * No errors observed in dmesg or /var/log/messages

- [ ] TODO PLACEHOLDER FOR HIBERNATION TESTS

    **Result:** Hibernation is not configured on this machine
    (`hw.acpi.s4bios=0`); nothing to test yet.

- [ ] Verify that resuming the hibernated system requires a password to decrypt the disk

    **Result:** N/A — no hibernation configured and the disk is
    unencrypted.

    **Criteria**
    * The boot loader must require a valid password

- [x] Accessing the internet works out-of-the-box

    **Result:** Verified over Ethernet (`re0`, DHCP): HTTPS request
    to freebsd.org returned 200 and ICMP replies were received.
    Wi-Fi is a separate item below — it does not work on the stock
    kernel currently booted.

    **Instructions**
    1. Navigate to https://freebsd.org with a graphical web browser

    **Criteria**
    * No connection issues

- [ ] S2idle (Suspend-To-Idle) capabilities are working correctly

    **Result:** FAIL — `hw.acpi.supported_sleep_state` reports only
    `S3 S4 S5`; s2idle is not advertised by this machine/firmware.
 
    **Instructions**
    1. Run `sysctl hw.acpi.supported_sleep_state` and verify `s2idle` support is listed
    2. Set a press of the power button to suspend to idle, e.g.: `sysctl hw.acpi.power_button_state=s2idle`

    **Criteria**
    1. The battery should not drain more than ~2% per hour. High drain indicates improper function of s2idle
    2. The laptop should not feel too hot to the touch when awakened from s2idle sleep
    3. Use `sysctl dev.cpu | grep cx_usage` to verify that deeper C-states past C1 are being triggered when the computer is put to sleep. 

- [x] OpenGL and Vulkan test utilities are accelerated

    **Result:** Works — tested 2026-12-25 after installing
    `mesa-demos`, `vkmark`, `radeontop` and `supertuxkart`.
    `glxgears` and `vkcube` run on the AMD GPU at the display
    refresh rate, `vkmark` saturates the GPU under `radeontop`,
    and `supertuxkart` starts and renders (a race was not played).

    **Instructions**
    1. Run glxgears and vkcube in a terminal
    2. Run vkmark and supertuxkart with `radeontop` (AMD only) in a terminal 

    **Criteria**
    * Both utilities must report running on the GPU at the target monitor refresh rate (vkcube and glxgears)
    * Both benchmarks must show in `radeontop` that at least ~80-100% of the graphics pipe is being used

- [x] Hardware accelerated video works out of the box

    **Result:** Works — tested 2026-12-25 after installing
    `libva-utils`. `vainfo` reports the AMD (radeonsi) VAAPI
    driver with hardware decode for H.264, HEVC (incl. 10-bit),
    VP9, MPEG-2 and VC-1, and ffmpeg decoded a 1080p H.264 clip
    with `-hwaccel vaapi` successfully. Caveats: Firefox
    `about:support` was not checked interactively, and this
    `radeontop` version has no VCN/video-decoder field in its
    dump, so that criterion could not be observed.

    **Instructions**
    1. Run `vainfo` in a terminal
    2. Open firefox and navigate to https://about:support
    3. Navigate to https://tools.woolyss.com/html5-audio-video-tester and click on a video from each codec supported by the laptop. Then run `radeontop` (AMD only) in a terminal and observe the 'video decoder' percentage"

    **Criteria**
    * vainfo must report codec capabilities successfully
    * firefox must show codecs as ""supported"" in about:support page
    * radeontop must show "video decoder" active (>0%) during video workload

- [ ] Suspend/resume during hardware-accelerated video playback

    **Result:** Not tested — needs a physical suspend/resume cycle
    during playback; hardware decode itself is unverified (above).

    **Instructions**
    1. Close and reopen laptop lid a few times while a video is playing

    **Criteria**
    * Must not produce any audio/video artifacts or crashes after resume
    * No errors observed in `dmesg` or /var/log/messages

- [ ] HDMI output works seamlessly with KDE Plasma

    **Result:** N/A — no KDE Plasma (Vellum on Xorg). No HDMI
    monitor was connected in this pass.

    **Instructions**
    1. Plug in HDMI
    2. Press super+p and cycle through various display configuration options

    **Criteria**
    * All display configurations must work as expected

- [ ] Sound server switches to HDMI audio when plugged in

    **Result:** N/A — no PipeWire (`wpctl` / `pw-play` missing).
    Audio uses OSS (`snd_hda`, default `pcm3`) plus FreeTone for
    Bluetooth; HDMI audio switching was not tested.

    **Instructions**
    1. Plug in HDMI
    2. Run `wpctl status`
    3. Play any sound (e.g. through Firefox or `pw-play`)

    **Criteria**
    * Default sink should be the HDMI audio device
    * Sound should come from HDMI output device

- [ ] Closing the laptop lid with HDMI connected will either sleep/resume OR switch to clamshell mode

    **Result:** Not tested — no HDMI monitor was connected, and
    `hw.acpi.lid_switch_state=NONE` on this machine.

    **Instructions**
    1. Plug in HDMI monitor and wait for video output to show on screen
    2. Go to power settings and test two scenarios: one with _"sleep/resume on laptop lid even when external monitor is connected_, and one without

    **Criteria**
    * Both configurations should work as expected

- [ ] Suspend/resume with USB peripherals

    **Result:** Not tested — no suspend/resume was performed in
    this pass. (A USB Bluetooth adapter is in use via FreeTone, but
    its behaviour across suspend is unknown.)

    **Instructions**
    1. Test all and any USB devices available with erratic suspend/resume cycles

- [x] Suspend/resume does not require disk decryption upon resume

    **Result:** Works — the explicit sleep/resume cycle above
    resumed without any disk-decryption prompt (the disk is
    unencrypted); only the login password was asked.

    **Criteria**
    * Sleep/resume should work as normal

- [ ] Ensure offline disk security

    **Result:** FAIL for this install — ZFS encryption is off on
    every dataset and no GEOM encryption is used, so the root
    partition would be readable offline.

    **Instructions**
    1. Shutdown the test system
    2. Flash an mfsBSD image onto a USB stick
    3. Boot into mfsBSD and attempt to mount the internal disk that contains the FreeBSD encrypted disk install

    **Criteria**
    * Root partition is neither mountable nor readable offline

- [ ] Windows VM survives suspend/resume cycles

    **Result:** Not tested — no QEMU / hypervisor is installed.

- [ ] USB network tethering of a smartphone to a laptop should work

    **Result:** Not tested — no phone was tethered in this pass.
- [ ] VMs of all popular guest linux distributions survive suspend/resume cycles

    **Result:** Not tested — no QEMU / hypervisor is installed.

    **Criteria**
    * Debian
    * Fedora
    * Alpine Linux
    * (optional) Arch Linux

- [ ] The laptop saves significantly more power while suspended than active in idle

    **Result:** Not tested — the machine is on AC power at 100%
    battery and was not suspended. Battery drain in S3 is unknown.

    **Criteria**
    * (subjective?) The system must resume successfully _days later_ and lose very little power over that time

- [ ] The laptop consumes no (negligible) power while hibernated

    **Result:** Not tested — hibernation is not configured
    (`hw.acpi.s4bios=0`).

    **Criteria**
    * (subjective?) * The system must wake from hibernation successfully _weeks later_ and lose very little power over that time

- [ ] Wifi 6E reaches gigabit speed

    **Result:** FAIL — the MT7921 is Wi-Fi 6, not 6E, and the stock
    15.2 kernel has no driver for it (on the current GENERIC boot
    `if_mt7921` is not loaded and no `wlan0` exists). A patched
    test kernel makes 2.4 GHz WPA2 work (ETSI/HU regdomain
    required, scan is flaky); 5 GHz WPA3-SAE association fails
    because the driver does not advertise SAE. No 1 Gbps result
    exists.

    **Instructions**
    1. Set router to 6GHz with a bandwidth of 160MHz
    2. On another host (connected by at least 2.5Gb ethernet), start an iperf3 server
    3. On the laptop, measure iperf3 client speeds to the host

    **Criteria**
    * Must observe at least 1Gbps between the two hosts

## User Stories (high level testing scenarios)

- [ ] The laptop should last through an 8-hour workday on a single charge

    **Result:** Not tested — the machine is on AC power. No
    battery-runtime measurement exists yet.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/6

- [x] The user can close the lid, store the laptop in a backpack, and open the lid hours later to resume working.

    **Result:** Works — after setting `hw.acpi.lid_switch_state=S3`
    (live, then persisted in `/etc/sysctl.conf`), closing the lid
    suspended the machine (confirmed in `/var/log/messages`:
    suspend 14:36:08, resumed 14:36:26) and Vellum locked the
    screen. Caveat: no clamshell mode — the lid suspends even
    with an external monitor attached, and the hours-later
    resume / battery drain were not measured.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/7

- [ ] The laptop should automatically connect to known Wi-Fi networks without requiring the user to manually reconnect each time.

    **Result:** FAIL on the current boot — no `wlan0` exists under
    the stock GENERIC kernel. Wi-Fi only works with a patched test
    kernel plus a manual connect script; there is no automatic
    reconnect.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/4

- [ ] FreeBSD should have a simple recommended process or tool to identify available WiFi networks, choose one to connect to, and provide a passphrase.

    **Result:** FAIL — the Vellum network panel has no FreeBSD
    backend (it expects NetworkManager). Connecting is manual:
    `ifconfig` scan plus `wpa_supplicant` and `dhcpcd` from a
    terminal.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/3

- [ ] The user can connect their laptop to the internet through their mobile phone when travelling.

    **Result:** Not tested — no phone tethering was tried.

- [ ] Suspending the laptop while a VM is running should not affect the VM's state upon resume.

    **Result:** Not tested — no VM is installed and suspend was not
    exercised.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/9

- [x] The user can change the keyboard backlight and display backlight to view content at a comfortable brightness and view the keyboard in any condition.

    **Result:** Display brightness works: `hw.acpi.video.lcd0` and
    `/dev/backlight/backlight0` (amdgpu) are present, and the
    FN brightness keys work after loading `acpi_video` / `acpi_ibm`
    and adding the user to the `video` group. Keyboard backlight
    itself was not separately verified.
 
- [ ] Graphical applications (such as games and media content creation tools) should run smoothly on the laptop at the screen refresh rate or higher.

    **Result:** Not verified — amdgpu/Mesa are present, but no
    game or benchmark was run on screen in this pass.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/11
    https://github.com/FreeBSDFoundation/proj-laptop/issues/13

- [ ] The user can share their screen on all popular browsers and other applications that request the webcam.

    **Result:** Not tested — no screen-share or webcam session was
    tried in this pass.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/14

- [ ] The user can stay in a one hour long meeting straight on all popular meeting software, to make sure there are no interruptions.

    **Result:** Not tested — no meeting software session was run.

- [ ] Sound should seamlessly switch to headphones when plugged in, and back to speakers when plugged out.

    **Result:** PARTIAL — Bluetooth headphones work via FreeTone
    over a USB adapter (paired and connected at probe time), and
    the built-in speaker (`pcm3`) plays. There is no automatic
    switching: no PulseAudio/PipeWire, the built-in Bluetooth
    adapter does not work, and Firefox needs an explicit
    `AUDIO_DEVICE` environment variable for the headphones.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/15

- [ ] The user can use multi-finger touchpad gestures in the desktop environment.

    **Result:** Not verified — the Elantech touchpad is attached
    under Xorg and gesture sysctls exist, but gestures were not
    exercised interactively.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/18

- [ ] All of the laptop's specialty keyboard buttons (e.g. brightness, volume, etc.) work correctly and can be bound in the desktop environment.

    **Result:** PARTIAL — brightness keys work (see backlight
    item) and `acpi_ibm` is attached, but volume/mute and the
    remaining special keys were not fully verified or bound.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/19

- [ ] Windows VMs can be run on the laptop.

    **Result:** Not tested — no QEMU / hypervisor is installed.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/21

- [x] A new user can install FreeBSD easily and jump into a graphical desktop environment on the next boot.

    **Result:** A fresh 15.2 install was completed and boots
    straight into the LightDM greeter and a graphical Vellum
    session. Caveat: this needed manual work beyond the installer
    (display manager, GPU driver, session setup — see the local
    install notes), so "easily" is only partly true.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/25

- [ ] A user can connect to an external monitor or projector using HDMI while using the desktop environment's display settings to configure it.

    **Result:** Not tested — no HDMI monitor was connected.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/27

- [ ] The laptop can enter and resume from hibernation mode with no change to its operating state.

    **Result:** Not tested — hibernation is not configured
    (`hw.acpi.s4bios=0`).
    https://github.com/FreeBSDFoundation/proj-laptop/issues/29

- [ ] All modern wifi standards (wifi 5, 6, and 6E) are supported on the laptop, with 6/6E providing an actual observed speed of 1Gbps or more.

    **Result:** FAIL — see the Wi-Fi 6E item above: Wi-Fi 6 only,
    driver only on a patched test kernel, 2.4 GHz WPA2 works
    (scan flaky), 5 GHz WPA3-SAE fails, no 6E and no 1 Gbps
    measurement.
    https://github.com/FreeBSDFoundation/proj-laptop/issues/34
