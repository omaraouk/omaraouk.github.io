# Linux early boot and the LUKS prompt

This sequence describes the investigated `initramfs-tools` boot path. The exact ordering can vary with distribution configuration; the steps below reflect the inspected Mint setup.

```mermaid
flowchart TD
    A[1. GRUB loads kernel and initramfs] --> B[2. Initramfs /init mounts proc, sysfs, devtmpfs and prepares /run]
    B --> C[3. init-top scripts run; included kernel modules load]
    C --> D[4. init-premount scripts run]
    D --> E[5. Local root setup runs local-top scripts]
    E --> F[6. cryptroot runs last in local-top]
    F --> G[7. cryptsetup requests LUKS passphrase]
    G --> H{Passphrase accepted?}
    H -- No, attempts remain --> G
    H -- Yes --> I[8. Encrypted mapping is created and root filesystem mounts]
    I --> J[9. Initramfs hands off to normal system init]
    J --> K[10. Normal system services start BlueZ and connect Bluetooth HID]
```

## Step-by-step

1. **GRUB** loads the selected Linux kernel and its matching initramfs from `/boot`. GRUB configuration and LUKS setup are separate layers; this investigation did not change GRUB.
2. **Initramfs initialization** starts `/init`, which prepares basic pseudo-filesystems and runtime directories before the installed root is available.
3. **Kernel module loading** loads modules included in the image. With `MODULES=most`, the image includes broad storage/filesystem support, not an assurance that all currently used hardware drivers and firmware are present.
4. **`init-premount`** scripts run after the initial module load and before local root mounting.
5. **`local-top`** scripts prepare devices needed to make the local root available.
6. **`cryptroot`** is ordered last in the inspected `local-top` scripts so the encrypted root device can be opened after other local setup.
7. **LUKS unlock** is interactive in this configuration. `cryptsetup` obtains a passphrase from the early console/Plymouth path and tries the configured number of times.
8. **Root mounting** can proceed only after the encrypted mapping exists. The initramfs mounts the root filesystem through that mapping.
9. **Normal system boot** takes over after initramfs has established and mounted root.
10. **Bluetooth startup** occurs later when the installed system starts its normal BlueZ service environment, loads the adapter’s firmware, reconnects its stored devices, and exposes Bluetooth HID input.

## Why the K811 is unavailable at step 7

The keyboard is a Bluetooth HID device. In the inspected initramfs, Bluetooth transport modules, Intel Bluetooth firmware, BlueZ, and D-Bus are absent. The host-side BlueZ bond is stored under `/var/lib/bluetooth` on encrypted root, which cannot be read until after step 7. A plain copy of that bond into an initramfs on separate unencrypted `/boot` would cross the security boundary by exposing pairing credentials.

## Required order for a hypothetical implementation

A future implementation would need to initialize the controller, load firmware, start a Bluetooth manager, provide protected bond credentials, reconnect the K811, and expose a working HID device **before** step 7. No such implementation was built or tested here. See the [investigation](../investigation.md) for the feasibility and security assessment.
