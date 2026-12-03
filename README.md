# Headless Omarchy boot with TPM unlock

This project provides a command-line tool to diagnose and stage a TPM unlock test boot on Omarchy. It targets the standard x86-64 Limine setup with a unified kernel image (UKI) and Btrfs on a LUKS2 root volume. The disk passphrase remains the recovery path.

## Use the script

From the repository directory, review the script and run its help or diagnostics.

```sh
./omarchy-tpm-boot --help
sudo ./omarchy-tpm-boot doctor
```

`doctor` reads the installed Omarchy UKI and tests the enrolled TPM token against the root volume. It exits with an error if either check fails. A UKI can lack TPM support even when the token itself works.

Staging supports the stock Omarchy mkinitcpio hook layout on systems that already have Secure Boot disabled. Before staging, confirm that you have the working disk passphrase, an off-device boot configuration backup, and local access to the Limine menu. If the token test fails, diagnose the TPM policy first. Any new enrollment is a separate manual step.

```sh
sudo ./omarchy-tpm-boot stage
```

`stage` requires a working TPM token. It builds and validates a separate UKI for the running kernel and adds **Omarchy TPM unlock test** to Limine. The existing Limine default entry and timeout stay in place. Reboot when ready and select the test entry. Verify that the disk unlocks without typing the passphrase. If the machine is configured for headless use, also verify that it reaches the `tty1` login prompt and that SSH is reachable before signing in. The script leaves desktop and SSH configuration alone.

Use the regular Limine entry to recover if the test fails. Remove the test entry and its image with:

```sh
sudo ./omarchy-tpm-boot unstage
```

Stage a fresh test image after kernel updates. This tool is for supervised testing, with permanent boot configuration and kernel update integration left to a separate step.

## Why an update can bring back the disk prompt

A unified kernel image (UKI) rebuilt with the BusyBox `encrypt` hook can prompt for the LUKS passphrase. A LUKS2 token enrolled with `systemd-cryptenroll` needs the systemd initramfs with `sd-encrypt` to unlock at boot.

A TPM enrollment can also stop working if its policy no longer matches platform measurements. Test for this independently of inspecting the UKI. [systemd-cryptenroll manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html)

## Diagnose the boot manually

1. Identify the running kernel, boot entry and encrypted backing volume. Use `uname -r`, `bootctl status`, `findmnt /` and `lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINTS`. Confirm the backing volume before running any cryptsetup command.
2. Inspect the initramfs from the UKI that the boot entry actually uses. The package build log and the current mkinitcpio configuration help explain how it was built. If the UKI embeds its initramfs, extract the `.initrd` section with `objcopy --dump-section` into a temporary directory, supplying a separate output ELF file, then list the extracted image with `lsinitcpio`. The expected components include `systemd-cryptsetup-generator` and `libcryptsetup-token-systemd-tpm2.so`. [mkinitcpio manual](https://man.archlinux.org/man/mkinitcpio.8)
3. Test the enrolled token from the running system. Replace `/path/to/root-luks-device` with the confirmed LUKS2 backing device before running this check. It tests a key without creating another mapping or prompting for the fallback passphrase.

   ```sh
   sudo cryptsetup open --test-passphrase --token-only --token-type systemd-tpm2 /path/to/root-luks-device
   ```

## Stage and test recovery manually

1. Verify the existing passphrase, back up the boot files, and store an access-restricted LUKS header backup outside the encrypted root volume. Keep the existing manual-unlock boot entry selectable and have local display, keyboard and recovery media for the first reboot.
2. Build a separate systemd UKI for the installed kernel. Check the effective hook list after all distribution drop-ins. Start from the running setup, preserving the hooks for hardware, console layout, filesystem and snapshots that your system needs.
3. Confirm the new image includes `sd-encrypt`'s cryptsetup generator and TPM2 token plugin. Verify that early userspace receives the correct root mapping and the TPM option. For a systemd kernel command line, this can be done with `rd.luks.name` and `rd.luks.options` for the confirmed LUKS UUID, including `tpm2-device=auto`. Preserve the existing root, resume and filesystem arguments that apply to the machine. [systemd-cryptsetup-generator manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptsetup-generator.html)
4. If the token-only test fails with a policy mismatch, confirm that the machine is in the intended firmware and Secure Boot state before adding a replacement enrollment. Keep the passphrase slot and repeat the token-only test after enrollment. Unattended unlock trades the protection of a user-entered secret for hands-off boot. Its protection against physical tampering depends on the platform's verified boot chain and TPM policy. [systemd TPM2 enrollment documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html)
5. Select the staged image for a supervised reboot. Confirm that the drive unlocks without typing a passphrase, that the local screen reaches `tty1`, and that SSH or the expected network service is reachable before any local login. Use the existing manual-unlock entry if the test fails. Promote the new entry only after a successful test, then verify the effective build configuration and repeat the boot check after kernel or bootloader updates.

## Validation

- On an Omarchy host, an independently staged systemd UKI booted without a disk passphrase. The journal showed `tty1` and SSH started before the first local login. The desktop started later when launched manually.
- The script's diagnostic and temporary UKI build were exercised on the host. Limine entry staging and removal were checked with fixtures.
- Verify the default boot entry separately after promotion and repeat the check after kernel or bootloader updates. The script prepares a supervised test boot. [Omarchy security documentation](https://omarchy.org/manual/security/)
