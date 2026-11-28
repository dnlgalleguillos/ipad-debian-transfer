**English** | [Español](README.es.md)

# Transfer photos from Debian (GNOME) to a 4th-generation iPad (iOS 10.3.3)

A guide and script for sending photos from a **Debian 13 + GNOME** PC to a **classic iPad running iOS 10.3.3**, using only Python and Safari. Nothing needs to be installed on the iPad or on Debian.

> **The problem:** in GNOME Files the iPad shows up as a camera, and you cannot paste photos into it from Debian. This guide explains why and how to work around it.

---

## Table of contents

1. [Tested device](#tested-device)
2. [PC environment](#pc-environment)
3. [Why you can't paste a photo directly](#why-you-cant-paste-a-photo-directly)
4. [Solution: local HTTP server + Safari](#solution-local-http-server--safari)
5. [Using the script](#using-the-script)
6. [Alternative method: LocalSend with Share via link](#alternative-method-localsend-with-share-via-link)
7. [The other direction: iPad to Debian](#the-other-direction-ipad-to-debian)
8. [Troubleshooting](#troubleshooting)
9. [Security](#security)
10. [Alternatives](#alternatives)

---

## Tested device

| Field | Value |
|---|---|
| Device | iPad (4th generation), 9.7" Retina display |
| Model number | **MD510CI/A** (`CI` = Chile version) |
| Connectivity | Wi-Fi only (no cellular), Lightning connector |
| Release year | 2012 |
| Chip | Apple A6X |
| Nominal capacity | 16 GB (the system reports 13.05 GB usable) |
| iOS version | **10.3.3 (14G60)**, the last version this model supports |
| Name in Settings | `iPad` |

This information comes from **Settings → General → About** on the device itself. The serial number and the Wi-Fi/Bluetooth addresses are intentionally left out of this repository.

> **Note:** iOS 10.3.3 is the ceiling for this model, so many current apps (for example, the Nextcloud iOS app) can no longer be installed.

## PC environment

| Field | Value |
|---|---|
| System | Debian GNOME (kernel 6.12, Debian 13 "trixie") |
| File manager | GNOME Files (Nautilus) |
| iPad mount | GVfs (`gphoto2` and `afc`) |
| Tools used | `python3`, `gio`, `cp`, `hostname` |

---

## Why you can't paste a photo directly

When you connect the iPad over USB, GNOME mounts it in two different ways under `/run/user/$UID/gvfs/`:

| Mount | What it is | What it allows |
|---|---|---|
| `gphoto2:host=Apple_Inc._iPad_...` | The iPad seen as a **digital camera** (PTP protocol). Shows `DCIM/101APPLE`. | **Read-only**: you can copy photos to the PC. iOS does not allow writing to the camera roll over this protocol. |
| `afc:host=...` ("Documents on iPad") | **Apple File Conduit**, the protocol behind iTunes "File Sharing". | Only the folders of apps that enable file sharing. Never the Photos library. |

Result: Debian can **pull** photos off the iPad, but it **cannot push** them into the Photos app over USB using GNOME's tools.

You can check this from a terminal:

```bash
ls /run/user/$UID/gvfs/
```

## Solution: local HTTP server + Safari

The idea is to publish a folder from the PC on the local network using the web server built into Python, then open it from Safari on the iPad. Safari on iOS 10 lets you **long-press an image → Save Image**, which stores it in the Photos app.

### Step by step

1. **Connect both devices to the same network** (same router). Guest networks with client isolation can block the connection.

2. **Create the sending folder** and copy your photos into it:

   ```bash
   mkdir -p ~/Pictures/Enviar
   cp /path/to/your/photos/*.jpg ~/Pictures/Enviar/
   ```

3. **Find the PC's IP address:**

   ```bash
   hostname -I
   ```

   If there are several (wired and Wi-Fi), use the one on the network the iPad is connected to.

4. **Start the server** (it publishes only that folder, on port 8000):

   ```bash
   python3 -m http.server 8000 --directory ~/Pictures/Enviar
   ```

5. **On the iPad**, open Safari and go to `http://PC_IP:8000` (for example `http://192.168.1.16:8000`).

6. **Tap the file** to open the photo, **long-press it**, and choose **Save Image**.

7. **Check** that it appears in the Photos app.

8. **Stop the server** with `Ctrl+C` in the terminal.

## Using the script

The [`enviar.sh`](enviar.sh) script does steps 3 and 4 for you: it prints the addresses to open on the iPad and starts the server.

```bash
chmod +x enviar.sh
./enviar.sh                        # serves ~/Pictures/Enviar on port 8000
./enviar.sh ~/Pictures/Vacations   # serves a different folder
./enviar.sh ~/Pictures/Enviar 9000 # different folder and port
```

## Alternative method: LocalSend with Share via link

If you prefer a graphical app on Debian instead of the terminal, you can use [LocalSend](https://localsend.org/).

> **Important:** the LocalSend app **cannot be installed on this iPad**. The App Store requires iOS 12 or later, and this iPad stops at iOS 10.3.3. What works is the **Share via link** feature: LocalSend on Debian starts a small web server, and Safari on the iPad downloads the files from it. LocalSend only needs to be installed on the PC.

### Step by step

1. **Install LocalSend on Debian.** Packages for Linux are listed in the [official repository](https://github.com/localsend/localsend).

2. **Enable auto-accept for Share via link in LocalSend's settings.** In LocalSend on Debian, open **Settings** (Advanced settings) and turn on **Automatically accept requests in "Share via link" mode**, under **Send**. Until this is enabled, the iPad's page keeps waiting and nothing appears.

   ![LocalSend settings with "Automatically accept requests in Share via link mode" enabled](docs/images/localsend-settings.png)

3. **Select the photos** you want to send in LocalSend, then open **Share via link**. The screen shows a link such as `http://192.168.1.11:53317` (your IP and port will differ).

4. **Open the link in Safari on the iPad**, in a **normal tab** (not Private). The iPad page will say "waiting for response" until the PC accepts the request.

5. **Check the request on Debian.** The iPad appears under **Requests** as `Safari (iOS)` with the status **Accepted**. With the setting from step 2 turned on, it is accepted automatically. If you see a pending request instead, accept it.

6. **Save the photo.** The file list appears in Safari. Tap the file to open it, **long-press the image** and choose **Save Image**. Check the Photos app.

7. **Stop sharing.** Leave the Share via link screen (or close LocalSend) when you are done.

### Options on the Share via link screen

| Option | What it does | Recommendation |
|---|---|---|
| Encryption | Uses HTTPS | Leave **off**. Browsers reject LocalSend's self-signed certificate, and old Safari will not load the page. |
| Automatically accept requests | Accepts any device that opens the link (also in Settings, step 2) | Needed for this setup. Use it only on a network you trust. |
| Require PIN | Asks for a PIN in the browser | Optional extra protection. |

### About the "Multicast address" setting

In LocalSend's **Settings → Network** you will see a **Multicast address** (default `224.0.0.167`). LocalSend uses it to **discover other LocalSend apps on your local network**: each app announces itself on that address, and the others hear it and list the device.

- It is the **default value**, the same for every LocalSend user. It is not a private address of your PC or network, so it is safe to leave as is (and safe to show in screenshots).
- **Share via link does not use it.** Safari on the iPad connects directly to the `http://IP:port` link, so this setting does not affect this guide.
- It never leaves your local network. Some routers and guest Wi-Fi networks block multicast, which is why LocalSend sometimes cannot find devices.

### If the iPad stays on "waiting for response"

- Make sure you enabled **Automatically accept requests in "Share via link" mode** in Settings (step 2).
- Make sure Safari is **not in Private mode**. Old Safari can fail when a page stores session data in a private tab.
- Make sure you selected at least one file before opening Share via link.
- Reload the page on the iPad and accept the new request on Debian.
- Check that both devices are on the same network and that the PC firewall allows the port shown in the link.

If it still fails, use [`enviar.sh`](enviar.sh) above, which does not need an accept step.

## The other direction: iPad to Debian

This direction **does** work natively:

- In GNOME Files open **iPad → DCIM → 101APPLE**. Instead of copy and paste, **drag** the files to a folder (this tends to be more reliable with gphoto2).
- Or from the terminal:

  ```bash
  cp "/run/user/$UID/gvfs/gphoto2:host=Apple_Inc._iPad_<ID>/DCIM/101APPLE/IMG_1526.PNG" ~/Pictures/
  ```

  Replace `<ID>` with the one shown by `ls /run/user/$UID/gvfs/`.
- You can also import with **Shotwell**, which GNOME offers when it detects the iPad.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Safari won't load the page | Devices on different or isolated networks | Connect both to the same Wi-Fi or router; avoid the guest network. |
| Safari fails with one IP only | You used the IP of a different interface | Try the other IP shown by `hostname -I`. |
| "Could not connect" with the right IP | PC firewall | Check `sudo ufw status` and allow port 8000 (`sudo ufw allow 8000/tcp`); close it afterwards. |
| The image opens but there is no "Save Image" | You tapped instead of long-pressing | Long-press the image once it is open. |
| The iPad doesn't show up in GNOME Files | iPad locked or not trusted | Unlock it and tap **Trust** on the prompt. |
| `Address already in use` | Port 8000 is taken | Use another port, e.g. `./enviar.sh ~/Pictures/Enviar 8080`. |

## Security

- While the server is running, **anyone on your local network can see that folder**. Use a folder that contains only what you want to send, and **stop it with `Ctrl+C`** when you are done.
- The server uses plain HTTP with no password. Do not expose it to the Internet or open the port on your router.
- Do not publish your device's serial number or its MAC addresses (Wi-Fi/Bluetooth).

## Alternatives

- **Email:** send the photos to yourself and save them from Mail on the iPad.
- **VLC for iOS:** lets you drag files into its folder under "Documents on iPad". Useful for video, but it does not put photos in the camera roll.
- **LocalSend (app):** cannot be installed on this iPad (it needs iOS 12+), but its [Share via link](#alternative-method-localsend-with-share-via-link) feature works from Safari.
- **AirDrop:** not practical between Linux and iOS 10.

## License

[MIT](LICENSE)
