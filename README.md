# Headless Omarchy boot with TPM unlock

This project documents how to recover unattended boot on an Omarchy system with a LUKS2 root volume and Limine. On a successful boot, the TPM unlocks the root volume, network services become available, and the local display stays at the `tty1` login prompt until someone signs in. The disk passphrase remains the recovery path.

## Why an update can bring back the disk prompt

A unified kernel image (UKI) rebuilt with the BusyBox `encrypt` hook can prompt for the LUKS passphrase. A LUKS2 token enrolled with `systemd-cryptenroll` needs the systemd initramfs with `sd-encrypt` to unlock at boot.

A TPM enrollment can also stop working if its policy no longer matches platform measurements. Test for this independently of inspecting the UKI. [systemd-cryptenroll manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html)

## Diagnose the boot

1. Identify the running kernel, boot entry and encrypted backing volume. Use `uname -r`, `bootctl status`, `findmnt /` and `lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINTS`. Confirm the backing volume before running any cryptsetup command.
2. Inspect the initramfs from the UKI that the boot entry actually uses. The package build log and the current mkinitcpio configuration help explain how it was built. If the UKI embeds its initramfs, extract the `.initrd` section with `objcopy --dump-section` into a temporary directory, supplying a separate output ELF file, then list the extracted image with `lsinitcpio`. The expected components include `systemd-cryptsetup-generator` and `libcryptsetup-token-systemd-tpm2.so`. [mkinitcpio manual](https://man.archlinux.org/man/mkinitcpio.8)
3. Test the enrolled token from the running system. Replace `/path/to/root-luks-device` with the confirmed LUKS2 backing device before running this check. It tests a key without creating another mapping or prompting for the fallback passphrase.

   ```sh
   sudo cryptsetup open --test-passphrase --token-only --token-type systemd-tpm2 /path/to/root-luks-device
   ```

## Stage and test recovery

1. Verify the existing passphrase, back up the boot files, and store an access-restricted LUKS header backup outside the encrypted root volume. Keep the existing manual-unlock boot entry selectable and have local display, keyboard and recovery media for the first reboot.
2. Build a separate systemd UKI for the installed kernel. Check the effective hook list after all distribution drop-ins. Start from the running setup, preserving the hooks for hardware, console layout, filesystem and snapshots that your system needs.
3. Confirm the new image includes `sd-encrypt`'s cryptsetup generator and TPM2 token plugin. Verify that early userspace receives the correct root mapping and the TPM option. For a systemd kernel command line, this can be done with `rd.luks.name` and `rd.luks.options` for the confirmed LUKS UUID, including `tpm2-device=auto`. Preserve the existing root, resume and filesystem arguments that apply to the machine. [systemd-cryptsetup-generator manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptsetup-generator.html)
4. If the token-only test fails with a policy mismatch, confirm that the machine is in the intended firmware and Secure Boot state before adding a replacement enrollment. Keep the passphrase slot and repeat the token-only test after enrollment. Unattended unlock trades the protection of a user-entered secret for hands-off boot. Its protection against physical tampering depends on the platform's verified boot chain and TPM policy. [systemd TPM2 enrollment documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html)
5. Select the staged image for a supervised reboot. Confirm that the drive unlocks without typing a passphrase, that the local screen reaches `tty1`, and that SSH or the expected network service is reachable before any local login. Use the existing manual-unlock entry if the test fails. Promote the new entry only after a successful test, then verify the effective build configuration and repeat the boot check after kernel or bootloader updates.

## Scope

These notes describe build and inspection checks. Live boot validation is pending. The procedure requires verifying the actual image, boot configuration and recovery path on the target system. [Omarchy security documentation](https://omarchy.org/manual/security/)
