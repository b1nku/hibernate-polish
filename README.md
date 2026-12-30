# hibernate-polish

Two small fixes for hibernation on a Hyprland + Plymouth + mkinitcpio system:

1. **A finished splash on resume.** Loading a hibernation image freezes
   every program, Plymouth included, so the boot throbber stops mid-spin and
   stays frozen until the desktop is back. `plymouth-resume-end` asks
   Plymouth to play its end animation first, so the freeze lands on a
   finished logo.
2. **A power-off that actually happens.** On some machines (seen on an ASUS
   ROG Zephyrus G16 with Intel + NVIDIA graphics) the power-off after the
   image is written never finishes while Hyprland holds the display. The
   screen is dark, but the keyboard stays lit and the fans spin until you
   hold the power button. `hibernate-screen-off` turns the screen off and
   switches to a blank text console before hibernating, so the power-off
   completes.

Normal boots and plain suspend are not affected.

## Files

| File | Install to | What it does |
|---|---|---|
| `plymouth-resume-end` | `/etc/initcpio/plymouth-resume-end` | Initramfs script. If a hibernation image is waiting (the `HibernateLocation` EFI variable systemd sets), runs `plymouth quit --retain-splash` and waits at most 5 s for the end animation. |
| `initcpio-install-plymouth-resume-end` | `/etc/initcpio/install/plymouth-resume-end` | mkinitcpio hook. Adds the script and a drop-in that runs it just before `systemd-hibernate-resume.service`. |
| `90-plymouth-resume-end.conf` | `/etc/mkinitcpio.conf.d/` | Enables the hook (`HOOKS+=(plymouth-resume-end)`). |
| `hibernate-screen-off` | `/usr/lib/systemd/system-sleep/` | systemd-sleep hook for hibernate, hybrid-sleep and suspend-then-hibernate. Before sleep: DPMS off via `hyprctl`, then `chvt` to a free, cleared console. After: back to the desktop's console, DPMS on. |

## Requirements

- mkinitcpio with the `systemd` and `plymouth` hooks (systemd-based initramfs).
- Hibernation via systemd (`systemctl hibernate` / `suspend-then-hibernate`), UEFI.
- Hyprland. Both the Lua config (`hl.dsp.dpms`) and the classic `dpms`
  dispatcher work. `chvt` and `fgconsole` come from the `kbd` package.

## Install

```sh
sudo install -m644 plymouth-resume-end /etc/initcpio/plymouth-resume-end
sudo install -m644 initcpio-install-plymouth-resume-end /etc/initcpio/install/plymouth-resume-end
sudo install -m644 90-plymouth-resume-end.conf /etc/mkinitcpio.conf.d/
sudo install -m755 hibernate-screen-off /usr/lib/systemd/system-sleep/hibernate-screen-off
sudo mkinitcpio -P        # or limine-mkinitcpio on Limine setups
```

## Notes

- **suspend-then-hibernate** runs sleep hooks around both the suspend and
  the hibernate step. Switching back to Hyprland after the suspend, only to
  switch away again a second later, races with Hyprland releasing the
  display and brought the hang back on some nights. So after the suspend
  step the switch back is deferred to a transient unit
  (`hibernate-screen-restore`) that waits until the sleep service has
  finished. If systemd hibernates next, the screen simply stays on the blank
  console.
- How to tell a hung power-off from a clean one: the session still resumes
  afterwards either way, because the image was written. A large battery
  drop across a "hibernation" (`/var/lib/upower/history-charge-*.dat`) gives
  it away.
- Uninstall: delete the four files and rebuild the initramfs.
