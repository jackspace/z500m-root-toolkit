# How I Rooted an ASUS ZenPad 3S 10 in 2026 (And Put Claude Code on It)

## The Mission

I had an old ASUS ZenPad 3S 10 (Z500M, model P027) sitting in a drawer. MediaTek MT8176 processor, Android 7.0 Nougat, completely stock. The goal: root it, strip the bloatware, install open-source apps, set up SSH to my homelab, and turn it into a useful terminal tablet.

Spoiler: I ended up installing Claude Code on it too.

## What You Need

**Hardware:**
- ASUS ZenPad 3S 10 (Z500M / P027) on Android 7.0
- USB cable
- A PC running Windows with WSL (Ubuntu) installed

**Software (download these first):**
- [ASUS stock firmware](https://www.asus.com/supportonly/asus%20zenpad%203s%2010(z500m)/helpdesk_bios/) (WW version, safety net)
- [Diplomatic's bootloader unlock tool v0.6a](https://xdaforums.com/t/tool-unlock-bootloader-in-asus-zenpad-3s-10-z500m-p027.3730909/) (XDA attachment on the first post)
- [TWRP 3.2.1-0 for Z500M](https://xdaforums.com/t/twrp-recovery-asus-zenpad-3s-10-z500m.3758333/) (Diplomatic's build from XDA, NOT the official TWRP site)
- [Magisk v28.1 APK](https://github.com/topjohnwu/Magisk/releases/tag/v28.1) (DO NOT use v30.x, it causes boot loops on this device)
- ADB and fastboot (included in [Android platform-tools](https://developer.android.com/tools/releases/platform-tools))
- [usbipd-win](https://github.com/dorssel/usbipd-win) for USB passthrough to WSL

**Important:** The ASUS Z500M uses a proprietary fastboot protocol that only works from Linux. You cannot use Windows fastboot with this device. All fastboot commands must run from WSL.

## Phase 0: Backup Everything

Before touching anything, back up all critical partitions. Connect the tablet via USB with ADB debugging enabled.

```bash
# From ADB shell (or via root if available)
adb shell su -c 'dd if=/dev/block/mmcblk0p6 of=/sdcard/boot.img bs=4096'
adb shell su -c 'dd if=/dev/block/mmcblk0p7 of=/sdcard/recovery.img bs=4096'
adb shell su -c 'dd if=/dev/block/mmcblk0p4 of=/sdcard/lk.img bs=4096'
adb shell su -c 'dd if=/dev/block/mmcblk0p10 of=/sdcard/seccfg.img bs=4096'
adb pull /sdcard/boot.img
adb pull /sdcard/recovery.img
adb pull /sdcard/lk.img
adb pull /sdcard/seccfg.img
```

Keep the full stock firmware ZIP handy too. If anything goes wrong, you can always sideload it via recovery mode.

**Partition map for reference:**
```
boot:     mmcblk0p6   16MB
recovery: mmcblk0p7   16MB
lk:       mmcblk0p4   512KB
seccfg:   mmcblk0p10  512KB
system:   mmcblk0p26  3.75GB
userdata: mmcblk0p28  ~54GB
```

## Phase 1: Set Up WSL USB Passthrough

The Z500M's fastboot only works from Linux. To use it from a Windows machine, you need to pass the USB device through to WSL using usbipd.

### Step 1: Switch WSL to NAT mode

USB passthrough via usbipd requires NAT networking mode, not bridged. Edit `C:\Users\<you>\.wslconfig`:

```ini
[wsl2]
networkingMode=NAT
memory=8GB
processors=4

[boot]
systemd=true
```

If you have a static IP boot command in `/etc/wsl.conf`, comment it out temporarily:

```bash
# In WSL:
sudo sed -i 's/^command=/#command=/' /etc/wsl.conf
```

Restart WSL:
```powershell
wsl --shutdown
wsl -e echo "WSL restarted"
```

### Step 2: Bind and attach the USB device

When the tablet is in fastboot mode, it shows up as VID 0b05:7771. Bind and attach it:

```powershell
# Run as admin:
usbipd bind --force --busid 2-2

# Then (normal user):
usbipd attach --wsl --busid 2-2
```

Verify from WSL:
```bash
fastboot devices
# Should show your device serial
```

**Note:** Every time the tablet reboots or changes USB modes (ADB to fastboot, fastboot to recovery), you need to re-bind and re-attach. The VID:PID changes between modes.

## Phase 2: Unlock the Bootloader

The Z500M has a proprietary ASUS bootloader lock. Standard `fastboot oem unlock` does not work. There were two paths available:

1. **Official ASUS Unlock APK** (v9.1.0.6) - Still downloadable from the ASUS CDN but the verification server is decommissioned. Install it, run it, get a network error. Dead end.

2. **Diplomatic's unlock tool** (v0.6a from XDA) - A shell script that modifies the `seccfg` partition to flip the unlock flag. Runs on-device with root access. This is the path that works.

### The Catch

Diplomatic's tool needs root to run, but you need to unlock the bootloader to get permanent root. The trick: use TWRP's built-in root shell.

### Step 1: Tethered boot TWRP

From WSL, with the USB attached:

```bash
# Reboot tablet to bootloader
adb reboot bootloader

# Wait, re-attach USB to WSL, then:
fastboot boot twrp.img
```

**CRITICAL:** When TWRP boots, it will ask about mounting the system partition. Select **"Keep Read Only"**. Mounting system as read-write will brick the tablet.

### Step 2: Connect to TWRP via ADB

TWRP changes the device's USB identity (VID 18d1:4ee2). You need to re-bind with usbipd, then connect via ADB from WSL:

```bash
adb devices
# Should show device in "recovery" mode
adb shell id
# uid=0(root) - TWRP gives us root!
```

### Step 3: Mount system read-only

The unlock tool needs libraries from the vendor partition for TrustZone encryption. Mount it read-only:

```bash
adb shell mount -o ro /dev/block/mmcblk0p26 /system
```

Verify:
```bash
adb shell ls /system/vendor/lib64/
# Should list .so files
```

### Step 4: Push and run the unlock tool

```bash
# Extract the unlock tool
unzip unlock_tool_z500m_v0.6a.zip -d /tmp/unlock/

# Push to tablet
adb push /tmp/unlock/unlockbl.sh /data/local/tmp/
adb push /tmp/unlock/tool_bin_arc /data/local/tmp/
adb shell chmod 755 /data/local/tmp/unlockbl.sh /data/local/tmp/tool_bin_arc

# Create input file (the script is interactive)
adb shell 'echo 1 > /data/local/tmp/input.txt'
adb shell 'echo "Yes, I want to unlock" >> /data/local/tmp/input.txt'

# Run it
adb shell 'cd /data/local/tmp && export LD_LIBRARY_PATH=/system/vendor/lib64 && sh unlockbl.sh < /data/local/tmp/input.txt'
```

You should see:
```
Extracting binaries
Testing encryption
Reading bootloader config
Checking if config exists
Decrypting
Verifying
Backing up bootloader config to /sdcard/unlock_tool/encrypt-locked.bin
Setting lock state
Encrypting
Saving bootloader config
Done!
Please reboot your device.
```

### Step 5: Verify the unlock

```bash
adb shell reboot bootloader
# Re-attach USB to WSL
fastboot getvar unlocked
# unlocked: yes
fastboot getvar secure
# secure: no
```

You'll now see an "Orange State" warning at every boot. This is normal and expected with an unlocked bootloader.

**Important detail:** The bootloader variables will show:
```
unlocked: yes
secure: no
asus-unlocked: no
asuslock: yes
```

The ASUS-specific lock is still partially engaged. This means `fastboot flash` commands will still be rejected. But we can work around this using `dd` from TWRP (see Phase 3).

## Phase 3: Install Magisk (Root)

This is where things got interesting. Here is what does NOT work, and what does.

### What Does NOT Work

- **Magisk v30.x** causes boot loops on the Z500M. The patched boot image boots fine as a tethered boot (`fastboot boot`) but boot loops when permanently flashed. Reason unknown, but it is reproducible.
- **`fastboot flash boot`** is blocked by the ASUS-specific `asuslock: yes` flag, even though the standard `unlocked` flag is set to `yes`.
- **Manual `dd` of a Magisk-patched boot.img** (patched via `Magisk Manager > Select and Patch a File`) also causes boot loops. Same root cause as above.

### What DOES Work

The winning combination: **TWRP zip flash + Magisk Direct Install**.

### Step 1: Prepare the Magisk flashable zip

Rename the Magisk v28.1 APK to a .zip file:

```bash
cp Magisk-v28.1.apk Magisk-install.zip
```

Push it to the tablet:
```bash
adb push Magisk-install.zip /sdcard/Magisk-install.zip
```

### Step 2: Flash via TWRP

Boot into TWRP (tethered boot from fastboot, same as before). Then on the tablet:

1. Tap **Install**
2. Navigate to internal storage
3. Select **Magisk-install.zip**
4. Swipe to confirm flash
5. When it asks about installing the TWRP app, select **Do Not Install**
6. Tap **Reboot System**

### Step 3: Complete Magisk setup

After reboot, Magisk is partially installed. A few things need to happen:

1. **The stub app** will appear in your app list. Open it. It may ask "Upgrade to Full Magisk?" and tap OK.
2. If the full app download gets stuck, install it manually via ADB:
   ```bash
   adb install Magisk-v28.1.apk
   ```
3. Open Magisk Manager. It will show "Installed 28.1" with "Requires Additional Setup". Tap OK.
4. Select **Direct Install (Recommended)** when prompted.
5. Reboot.

### Step 4: Enable shell root access

After reboot, open Magisk Manager and go to the **Superuser tab** (shield icon at the bottom). You will see "Shell" with a toggle. **Turn the toggle ON.** Without this, ADB shell root requests will be silently denied.

### Step 5: Verify root

```bash
adb shell su -c id
# uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```

You have root.

## Phase 4: Debloat

With root access, you can disable all the pre-installed junk. Use `pm disable-user` rather than uninstalling system apps (safer, reversible).

### ASUS Bloatware

```bash
for pkg in \
  com.asus.quickmemo com.asus.quickmemoservice com.asus.music \
  com.asus.weathertime com.asus.livedemoservice com.asus.livedemo \
  com.asus.DLNA com.asus.gamewidget com.asus.taskwidget \
  com.asus.splendid com.asus.splendidcommandagent \
  com.asus.visualmaster com.asus.visualmastercommandagent \
  com.asus.supernote com.asus.ephotoburst com.asus.collage \
  com.asus.microfilm com.asus.zencircle com.asus.soundrecorder \
  com.asus.kidslauncher com.asus.playto com.asus.userfeedback \
  com.asus.loguploader com.asus.loguploaderproxy \
  com.asus.instantpage com.asus.ia.asusapp com.asus.smartcrop \
  com.asus.atd.smmitest com.ironsource.appcloud.oobe.asus; do
    adb shell pm disable-user --user 0 $pkg
done
```

### Google Bloatware

```bash
for pkg in \
  com.google.android.youtube com.google.android.music \
  com.google.android.videos com.google.android.apps.docs \
  com.google.android.apps.docs.oem com.google.android.apps.maps \
  com.google.android.apps.photos com.google.android.gm \
  com.google.android.talk com.google.android.calendar \
  com.google.android.googlequicksearchbox \
  com.google.android.marvin.talkback com.android.chrome; do
    adb shell pm disable-user --user 0 $pkg
done
```

### Other Junk

```bash
for pkg in \
  com.zinio.android.settings com.monotype.android.font.felbridge \
  com.monotype.android.font.syndor dk.icepower.icesound; do
    adb shell pm disable-user --user 0 $pkg
done
```

That is 46 apps disabled in about 30 seconds.

## Phase 5: Install Apps

```bash
# F-Droid (open-source app store)
adb install F-Droid.apk

# Termux (terminal emulator - MUST be F-Droid version, not Play Store)
adb install Termux.apk

# Firefox (v143.0.4 - last version supporting Android 7.0)
adb install Firefox.apk

# NewPipe (YouTube without ads)
adb install NewPipe.apk

# WireGuard (VPN)
adb install WireGuard.apk

# Password managers
adb install Bitwarden.apk
adb install 1Password.apk
```

**Compatibility notes for Android 7.0:**
- Firefox 144+ requires Android 8.0. Use v143.0.4 (the last compatible version).
- 1Password 8 requires Android 9+. Use 1Password 7.x.
- Bitwarden's current Kotlin app requires Android 10+. Use the Xamarin version (v2024.10.0).
- NetBird requires Android 8+. No version works on Android 7.0. Use WireGuard instead.

## Phase 6: Set Up SSH

### Generate or copy keys

If you have existing SSH keys, push them to Termux:

```bash
adb push ~/.ssh/id_ed25519 /sdcard/id_ed25519
adb push ~/.ssh/id_ed25519.pub /sdcard/id_ed25519.pub
```

Then write a setup script to copy them into Termux's home directory and configure your SSH hosts:

```bash
#!/system/bin/sh
TERMUX_HOME=/data/data/com.termux/files/home

mkdir -p $TERMUX_HOME/.ssh
chmod 700 $TERMUX_HOME/.ssh
cp /sdcard/id_ed25519 $TERMUX_HOME/.ssh/id_ed25519
cp /sdcard/id_ed25519.pub $TERMUX_HOME/.ssh/id_ed25519.pub

cat > $TERMUX_HOME/.ssh/config << 'EOF'
Host myserver
    HostName 192.168.1.100
    User myuser
    IdentityFile ~/.ssh/id_ed25519
    StrictHostKeyChecking accept-new
    ServerAliveInterval 60
EOF

chmod 600 $TERMUX_HOME/.ssh/config
chmod 600 $TERMUX_HOME/.ssh/id_ed25519
chown -R $(stat -c %u $TERMUX_HOME):$(stat -c %g $TERMUX_HOME) $TERMUX_HOME/.ssh
```

Run it via ADB root:
```bash
adb push ssh_setup.sh /sdcard/ssh_setup.sh
adb shell su -c 'sh /sdcard/ssh_setup.sh'
```

Then clean up the private key from shared storage:
```bash
adb shell su -c 'rm /sdcard/id_ed25519 /sdcard/id_ed25519.pub'
```

### Install SSH in Termux

Open Termux on the tablet and run:
```bash
pkg install openssh
```

If the default mirror is broken, set it manually:
```bash
echo "deb https://packages.termux.dev/apt/termux-main stable main" > $PREFIX/etc/apt/sources.list
apt update
apt install openssh
```

### Enable SSH server (optional)

Want to SSH into the tablet from your PC? In Termux:
```bash
sshd
passwd  # set a password
whoami   # note the username (e.g., u0_a112)
ifconfig wlan0 | grep inet  # note the IP
```

Then from your PC:
```bash
ssh -p 8022 u0_a112@<tablet-ip>
```

Termux uses port 8022, not 22.

## Phase 7: Homelab Dashboard

Create a simple HTML file with links to all your homelab services:

```html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Homelab</title>
<style>
  body { font-family: sans-serif; background: #1a1a2e; color: #eee; padding: 16px; }
  h1 { text-align: center; color: #e94560; }
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; }
  a.card { display: flex; flex-direction: column; align-items: center; justify-content: center;
    background: #16213e; border: 1px solid #0f3460; border-radius: 12px; padding: 16px;
    text-decoration: none; color: #eee; min-height: 90px; }
  a.card:active { background: #0f3460; border-color: #e94560; }
  .label { font-size: 0.85em; }
</style>
</head>
<body>
<h1>Homelab</h1>
<div class="grid">
  <a class="card" href="https://192.168.1.1:8006"><span class="label">Proxmox</span></a>
  <a class="card" href="http://192.168.1.2:8080"><span class="label">Traefik</span></a>
  <a class="card" href="http://192.168.1.3:3000"><span class="label">Gitea</span></a>
  <!-- Add your services here -->
</div>
</body>
</html>
```

Push it to the tablet and open in Firefox:
```bash
adb push homelab.html /sdcard/homelab.html
adb shell am start -a android.intent.action.VIEW -d 'file:///sdcard/homelab.html' -t 'text/html'
```

Bookmark it as your Firefox homepage.

## Bonus: Claude Code on a Tablet

Because why not?

SSH into Termux (much easier than typing on the tablet keyboard):
```bash
ssh -p 8022 u0_a112@<tablet-ip>
```

Install Node.js and Claude Code:
```bash
apt install nodejs -y
npm install -g @anthropic-ai/claude-code
claude --version
# 2.1.92 (Claude Code)
```

Run `claude` to authenticate and start using it. You now have an AI-powered terminal running on a 2016 Android tablet.

## Recovery Procedures

### If the tablet boot loops
1. Hold power for 15 seconds to force off
2. Power on + hold Volume Down to enter boot menu
3. Select Fastboot mode
4. From WSL: tethered boot TWRP, then `dd` the stock boot.img back:
   ```bash
   fastboot boot twrp.img
   # Select "Keep Read Only" on tablet
   adb push boot.img /data/local/tmp/stock_boot.img
   adb shell 'dd if=/data/local/tmp/stock_boot.img of=/dev/block/mmcblk0p6 bs=4096 && sync'
   adb reboot
   ```

### If everything is completely broken
1. Boot to recovery (Volume Down at boot menu)
2. Select "Apply update from ADB"
3. `adb sideload <firmware.zip>` with the official ASUS firmware
4. This restores completely to stock (but preserves the bootloader unlock)

## Lessons Learned

1. **ASUS decommissioned their unlock server.** The official unlock APK downloads fine but can't phone home. Community tools are the only path now.

2. **Diplomatic's tool needs TrustZone libraries.** Running it from TWRP without mounting /system read-only fails with "Testing encryption: exit code 2". Mount /system read-only first.

3. **Magisk v30.x is incompatible with the Z500M.** It installs fine but causes boot loops when permanently flashed. The v28.1 APK (flashed as a ZIP through TWRP, then completed via Direct Install) is the working combination.

4. **`fastboot flash` remains blocked even after unlock.** The ASUS-specific `asuslock` flag is separate from the standard Android `unlocked` flag. Diplomatic's tool flips the standard flag but not the ASUS one. Use `dd` via TWRP to write boot images directly.

5. **Magisk's Superuser tab has a Shell toggle that defaults to OFF.** Without flipping it on, all ADB root requests are silently denied. This took an embarrassingly long time to discover.

6. **The TWRP flash method works where manual patching doesn't.** Patching boot.img via Magisk Manager and writing it with `dd` causes boot loops. Flashing the Magisk APK as a ZIP through TWRP, then running Direct Install from within the app, produces a bootable result. The difference is likely in how Magisk handles dm-verity and AVB on this device.

7. **Android 7.0 app compatibility is shrinking fast.** Firefox, Bitwarden, 1Password, and NetBird have all dropped Android 7.0 support in their current versions. Stock up on the last compatible APKs while they are still available.

8. **WSL USB passthrough needs NAT mode.** Bridged networking with static IPs breaks usbipd's TCP connection. Switch to NAT, do your USB work, then switch back.

## Final State

A drawer tablet transformed into a homelab terminal:
- Rooted with Magisk v28.1
- 46 bloatware apps gone
- SSH configured to all homelab hosts
- Homelab dashboard in Firefox
- Claude Code installed and running
- Total cost: $0 and one late night
