# Detailed investigation

This document preserves the technical findings from the read-only investigation while omitting personal and device-specific identifiers. No boot configuration or initramfs changes were made.

## System under investigation

- Linux Mint Cinnamon.
- Root filesystem is LUKS encrypted.
- `initramfs-tools` uses `MODULES=most` and zstd compression.
- BlueZ 5.85, D-Bus, and the normal Bluetooth service stack are installed.
- Intel Wireless-AC 3168 USB Bluetooth adapter, handled by `btusb` and `btintel`.
- Logitech K811 Bluetooth 3.0 keyboard.

MAC addresses, filesystem UUIDs, usernames, local paths, pairing data, and raw personal system logs are omitted.

## Current boot architecture

The installed system uses `initramfs-tools` and `cryptsetup-initramfs`, not a systemd initrd. The initramfs `/init` mounts proc, sysfs, and devtmpfs, prepares `/run`, and then runs the early scripts.

The relevant order is:

1. `/scripts/init-top`
2. Included kernel modules are loaded.
3. `/scripts/init-premount`
4. Local root setup runs `/scripts/local-top`.
5. `cryptroot` opens the encrypted root mapping.
6. Root is mounted and startup continues into the installed system.

The packaged `scripts/local-top/cryptroot` script is ordered last in `local-top`. The initramfs copy of crypttab requests an interactive passphrase. The passphrase prompt occurs before encrypted root can be mounted.

## Initramfs contents and firmware

The inspected initramfs images contain cryptsetup support and the cryptroot boot scripts. They do not contain `btusb`, `btintel`, the Intel Bluetooth firmware, `bluetoothd`, or a D-Bus runtime. The UHID kernel module is present, but UHID is only the userspace-to-kernel HID transport interface; it does not provide Bluetooth radio control or authenticate a keyboard.

The installed system has the Intel controller firmware referenced in its ordinary boot log. A controller firmware load and activation are part of the successful normal boot, but that firmware is absent from the inspected initramfs images. `MODULES=most` does not include every currently loaded module, every firmware file, user-space daemon, dependency, or persistent state file.

## Bluetooth dependencies

An early Bluetooth environment would need all of the following:

1. Kernel Bluetooth core and USB transport/controller drivers, including `bluetooth`, `btusb`, and `btintel`, plus their module dependencies.
2. The matching Intel firmware and a wait for the HCI controller to initialize.
3. BlueZ `bluetoothd`, its shared libraries, configuration, and the system D-Bus bus, policies, and runtime directories.
4. Existing BlueZ device bond state and a reconnect flow for the K811.
5. Bluetooth HID transport. BlueZ 5 defaults to userspace HID through UHID; kernel HIDP is a documented alternative in the BlueZ input configuration.
6. A way to wait for a usable input device before `cryptroot` prompts and to fail safely if the keyboard does not reconnect.

USB HCI uses `btusb`; UART-specific `hciattach` is not required for this USB adapter. Device pairing in initramfs is not an adequate plan because the regular interactive pairing agent and persistent writable host state are not present there.

## Pairing state and reconnection

BlueZ’s default persistent storage is `/var/lib/bluetooth`, organized by local adapter and remote device. The device record can contain its link key and other pairing information. BlueZ’s documentation discourages direct external manipulation of this storage.

The Bluetooth directory is located on encrypted root in this configuration. Before root is unlocked, the initramfs cannot read that saved bond. Automatic reconnect therefore requires the matching host-side bond material in addition to the keyboard retaining its side of the bond. A trusted-device setting alone is not sufficient to recreate authentication state or guarantee reconnection.

Copying bond state to initramfs would make the key available before LUKS unlock. Because `/boot` is a separate unencrypted partition in this setup, putting the data there in plaintext would expose it. The Bluetooth state directory was not inspected during this investigation, and no pairing material was copied.

## HID transport assessment

BlueZ 5.85’s input configuration describes userspace HID (`UserspaceHID=true`) and kernel HIDP (`UserspaceHID=false`). With userspace HID, BlueZ uses UHID to register the device with the Linux HID subsystem; `/dev/uhid` and the `uhid` kernel support are needed. HIDP can change which HID path is used but does not initialize the adapter, load firmware, establish a secure connection, or supply a missing link key.

## Approaches evaluated

### Custom initramfs hook and scripts

A hook could include files in the image. An early boot script could load modules, start services, request reconnection, and precede cryptroot. This has to account for initramfs ordering, asynchronous HCI firmware startup, D-Bus policy, BlueZ runtime dependencies, keyboard timeouts, and eventual transition to the regular system. A hook is not sufficient on its own. Directly embedding the bond is unacceptable under the stated security requirements.

### Minimal BlueZ and D-Bus

Running a compact userspace stack is technically possible in an embedded-style environment. It still has a broad dependency surface and the same credential access challenge. Coordinating early BlueZ state with the later normal boot would need careful design and testing. This was not prototyped.

### Alternative early Bluetooth implementation

A custom HCI client or other early Bluetooth stack would still need firmware loading, pairing/link-key storage, authentication, reconnection, and HID integration. Kernel HIDP only addresses the HID transport after the Bluetooth connection exists. Reimplementing responsibilities handled by BlueZ would add maintenance and security risk. This was not prototyped.

### USB input fallback

A wired USB HID keyboard uses the ordinary USB/HID early input path and does not depend on BlueZ or Bluetooth bond state. Logitech specifies the K811 as Bluetooth 3.0 and describes the included Micro-USB cable as a charging cable. The practical fallback is a separate wired USB keyboard or a keyboard with a dedicated USB receiver.

## Security and recovery

- Keep LUKS and the interactive passphrase prompt enabled.
- Do not put BlueZ pairing keys in plaintext in an initramfs stored on unencrypted `/boot`.
- Retain an independent wired USB keyboard path.
- No existing protected credential-unseal mechanism was confirmed. A TPM-sealed or external protected store would be a separate security design and is untested.
- If an experimental future image prevents boot, reveal GRUB, select a known-good kernel/initramfs, and unlock with USB HID. The inspected system had both kernel generations present, but do not remove a fallback image until successful boot has been verified.

## Testing plan for a future prototype

No prototype or boot test was performed. Any later experiment should:

1. Use a separate test initramfs and boot entry, preserving a known-good image and recovery path.
2. Verify included modules, firmware, BlueZ and D-Bus binaries, libraries, policies, and configuration by listing the image.
3. Confirm controller firmware activation before `cryptroot` starts.
4. Verify a pre-paired keyboard reconnects through cold boot and keyboard power cycles without an interactive pairing prompt.
5. Confirm that no bond key is present in plaintext in the image or on `/boot`; test failure behavior for any credential unseal mechanism.
6. Test unavailable adapter, out-of-range keyboard, low battery, reconnect timeout, failed passphrase attempts, wired USB fallback, and transition to normal system boot.
7. Repeat after relevant kernel, BlueZ, firmware, or initramfs-tools updates.

## Evidence boundaries

### Confirmed by read-only inspection

- Initramfs configuration, crypttab settings, GRUB defaults, initramfs startup order, packaged cryptroot ordering, installed package versions, firmware presence on the installed OS, and inspected image contents.
- Normal boot uses the Intel Bluetooth firmware path and BlueZ later exposes the K811 as Bluetooth HID, based on the user-provided diagnostics.

### Technical conclusions

- The Bluetooth stack is absent from the inspected initramfs, which explains the keyboard’s lack of input at the early prompt.
- A complete early BlueZ stack is theoretically possible, but safely providing bond credentials is the principal obstacle in this encrypted-root/separate-boot layout.
- Plaintext bond data in unencrypted initramfs would violate the stated security requirements.

### Proposed future work and untested ideas

- A protected credential provisioning/unseal design and minimal BlueZ initramfs are possible future engineering work, not a tested implementation.
- No custom hook, boot script, D-Bus configuration, credential mechanism, or changed crypttab entry is included in this project.
