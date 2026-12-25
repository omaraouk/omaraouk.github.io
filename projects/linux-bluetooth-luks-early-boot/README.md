# Linux Bluetooth HID Support During LUKS Early Boot

**Category:** Linux Systems Engineering / Security

**Status:** Read-only investigation; no boot changes or initramfs rebuilds were performed.

## Project overview

This case study investigates whether a Logitech K811 Bluetooth keyboard can enter a LUKS passphrase before an encrypted Linux root filesystem is mounted. It follows the early-boot path from GRUB through `initramfs-tools`, the `cryptroot` hook, and normal Bluetooth service startup. The result is an engineering assessment of the required stack and the security boundary around Bluetooth bond credentials.

## Problem statement

The K811 works after Linux Mint starts but does not provide input at the disk unlock prompt. The prompt runs in initramfs, before the encrypted root filesystem—and therefore the normal system’s BlueZ state—is available. The investigation asked whether Bluetooth could be initialized early enough to reconnect the existing keyboard safely.

## Hardware and software environment

- Linux Mint Cinnamon with an initramfs-based boot process.
- LUKS-encrypted root filesystem.
- `initramfs-tools`, `MODULES=most`, zstd-compressed initramfs.
- BlueZ 5.85 and D-Bus installed in the normal operating system.
- Intel Wireless-AC 3168 Bluetooth adapter using `btusb` and `btintel`.
- Logitech K811, Bluetooth 3.0 keyboard.

Device addresses, filesystem UUIDs, local usernames, home-directory paths, and pairing data are intentionally omitted.

## Investigation methodology

The work was read-only. It inspected initramfs configuration, the crypttab and GRUB settings, packaged initramfs startup and `cryptroot` scripts, package versions, installed firmware, loaded module information, and the contents of both installed initramfs images. The Bluetooth state directory was not read or copied. No initramfs was rebuilt, no boot entry changed, and no boot tests were run.

## Key technical findings

### Confirmed findings

- `initramfs-tools` runs `/scripts/init-top`, loads the included modules, runs `/scripts/init-premount`, then enters the local root-mount path. `/scripts/local-top/cryptroot` runs before the root filesystem is mounted and is ordered last among local-top scripts.
- The early `cryptroot` mapping uses an interactive passphrase (`none` key file).
- The inspected images contained the cryptsetup early-boot scripts but no Bluetooth USB transport modules, Intel Bluetooth firmware, BlueZ daemon, or D-Bus runtime. The UHID module was present; that alone does not establish a Bluetooth connection or HID device.
- The installed firmware includes the Intel firmware named in the normal boot controller log. It was not present in either inspected initramfs.
- BlueZ stores adapter and device bond state under `/var/lib/bluetooth`. Since that directory is on encrypted root, it is unavailable before the LUKS prompt.

### Technical conclusions

The missing support is a full early-userspace dependency chain: controller and firmware initialization, Bluetooth connection management, access to the pre-existing authenticated bond, and Bluetooth HID transport. Copying kernel modules and firmware alone cannot provide this chain.

BlueZ 5 normally uses userspace HID through UHID. Its input configuration also documents kernel HIDP as an alternate mode. Either path still depends on a working Bluetooth link and host-side bond state. Pairing interactively in initramfs is not a practical substitute for a stored bond.

## Root cause

The keyboard is a Bluetooth HID device, not a USB HID keyboard. At the LUKS prompt, Linux is running from initramfs and has not mounted encrypted root. The boot image does not contain or start Bluetooth support, and the saved BlueZ bond is behind the very LUKS prompt that needs keyboard input. Bluetooth and the keyboard’s HID device are initialized later during normal system startup.

## Feasibility assessment

A purpose-built initramfs can theoretically run BlueZ and D-Bus, load the adapter driver and firmware, and establish a Bluetooth HID connection before `cryptroot`. This is substantially more than adding modules: it needs daemon binaries and libraries, D-Bus policy and runtime state, BlueZ configuration, an HCI readiness and reconnect flow, and a working HID transport.

The decisive issue is credential availability. Embedding BlueZ’s saved bond state in a normal initramfs on a separate unencrypted `/boot` would make pairing credentials available outside the encrypted root boundary. No protected credential-unseal design was present in the inspected system. A TPM-sealed or external-token design would be a separate, platform-specific security project and remains untested.

## Security considerations

Bluetooth bond state includes authentication key material. Storing a clear copy in an initramfs on unencrypted `/boot` weakens the protection provided by encrypted root: an attacker with access to `/boot` could obtain the Bluetooth credential and potentially impersonate a paired device. The project therefore does not recommend copying `/var/lib/bluetooth` into initramfs.

The existing LUKS passphrase remains the unlock mechanism. No crypttab change, automatic key file, or plaintext LUKS credential is proposed. Keep a wired USB keyboard available for recovery.

## Approaches evaluated

| Approach | Finding |
|---|---|
| Custom initramfs hook and early script | Can package components and order startup before `cryptroot`, but cannot solve secure bond access by itself. High maintenance. |
| Minimal BlueZ and D-Bus runtime | Technically possible, with significant runtime/configuration work and the same bond credential problem. Untested. |
| Alternative Bluetooth implementation | Would still need firmware, authenticated reconnection, Bluetooth security, and HID transport. Reimplementing BlueZ responsibilities adds risk. Untested. |
| USB HID fallback | Most reliable. A separate wired keyboard works with the early USB/HID stack. Logitech describes the K811’s Micro-USB cable as a charging cable and specifies Bluetooth connectivity. |

## Final recommendation

Use a wired USB keyboard, or a keyboard with a dedicated USB receiver, to enter the LUKS passphrase. Retain the K811 for normal desktop operation. This is reliable and keeps Bluetooth pairing state inside encrypted root without altering the current cryptsetup configuration.

## Lessons learned

- Early boot is a separate runtime environment; packages and modules available after boot are not automatically in initramfs.
- Drivers and firmware are only part of Bluetooth HID support. Connection management, authentication state, D-Bus/BlueZ behavior, and the HID transport all matter.
- The location of credentials can be more decisive than whether a feature is technically implementable. Here, initramfs must run before the filesystem that protects the existing bond is unlocked.
- Preserve a simple, independent recovery input path when working on encrypted boot.

## Detailed documentation

- [Detailed investigation](investigation.md)
- [Early-boot sequence](architecture/boot-sequence.md)

## References

- [initramfs-tools script and hook documentation](https://manpages.ubuntu.com/manpages/focal/man7/initramfs-tools.7.html)
- [Debian cryptsetup initramfs debugging documentation](https://cryptsetup-team.pages.debian.net/cryptsetup/README.debug.html)
- [BlueZ settings storage format](https://github.com/bluez/bluez/blob/master/doc/settings-storage.txt)
- [BlueZ input configuration: UHID and HIDP](https://github.com/hadess/bluez/blob/master/profiles/input/input.conf)
- [Linux kernel UHID documentation](https://www.kernel.org/doc/html/latest/hid/uhid.html)
- [Logitech K811 technical specifications](https://support.logi.com/hc/en-us/articles/360023464673-Logitech-Bluetooth-Easy-Switch-Keyboard-K811-Technical-Specifications)
- [Logitech K811 charging instructions](https://support.logi.com/hc/en-us/articles/360023251474-Charging-the-K811-Bluetooth-keyboard)
