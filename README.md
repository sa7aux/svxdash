# SVXDash

SvxLink on Alpine Linux for the Raspberry Pi, with a web dashboard. Write one card, power it on, and set it up in your browser.

## Install, step by step

You need: a Raspberry Pi, the SVXSpot radio board, a microSD card (8 GB or larger), and a card reader for your computer.

The image is small (about 1.8 GB) and **grows to fill the whole card by itself** the first time the Pi starts — you do not have to resize anything.

**1. Download the image.** Go to [Releases](../../releases) and download the file named

> `svxspot-alpine-<version>-aarch64.img.xz`

(the newest version). You do not need to unzip it. The `.sha256` file next to it is only to check the download if you want to.

**2. Write it to the card.** The easiest way, on Windows, macOS or Linux, is **Raspberry Pi Imager** — download it from <https://www.raspberrypi.com/software/>:

   1. Put the card in the reader.
   2. Open Raspberry Pi Imager.
   3. **Choose device** → your Raspberry Pi model (or skip it).
   4. **Choose OS** → scroll to the bottom → **Use custom** → pick the `svxspot-alpine-…img.xz` file you downloaded.
   5. **Choose storage** → your card. *(Be careful to pick the card, not your own hard drive.)*
   6. **Next**. If it asks about OS customisation, choose **No, write as it is / Edit settings → nothing** — do not change anything.
   7. **Write** and wait. Done.

   Prefer something else? **balenaEtcher** (<https://etcher.balena.io/>) works the same way: *Flash from file* → the `.img.xz` → *Select target* (your card) → *Flash*. On Linux you can also use `dd` — see the end of this file.

**3. First start.**

   1. Take the card out of the reader, put it in the Raspberry Pi, connect the SVXSpot board, and plug in power.
   2. Wait a minute or two the first time — it grows the card and gets ready.
   3. On a computer or phone **on the same network**, open the node in a browser: try **`https://svxspot/`**, or the IP address your router shows for the new device.
   4. Your browser will warn that the certificate is not trusted (that is normal — the node makes its own). Click **Advanced → continue** to the page.
   5. Log in: user **`svxlink`**, password **`raspberry`**.

**4. Set it up.** Accept the terms, then follow **Quick setup** — it walks you through, one step at a time:

   language → keyboard → network and node name → **your own new password** → time zone → the radio → your station and reflector (**your callsign**).

   Press **Finish** on the last step. The node restarts by itself, and after a minute it is running and connects to the reflector.

> If your callsign is brand new to the reflector, it may wait until the reflector's owner approves its certificate — it connects by itself once that is done.

That is it. Later you can open the dashboard any time to change settings, watch who is on air, update the software (**Admin → Updates**), add more dashboard logins or turn on SSH (**Security**).

## How updates work

A node checks here by itself. When there is a new version, **Admin → Updates** shows it, and you install it with one click. If a new version fails to start, the node automatically goes back to the previous one.

- `latest` tells the nodes which version is the newest.
- `svxlink-v3.25` does the same for SvxLink, for nodes with Alpine 3.25. SvxLink is sent ready built, and a node only fetches the files that have changed.
- Every version, and every image, is under [Releases](../../releases).

The update files are signed and encrypted, and are only of use to a SVXDash node.

## Writing the card with `dd` (Linux, advanced)

```sh
# find the card's device first (e.g. /dev/sdX or /dev/mmcblk0) and be certain it is the card
lsblk
xzcat svxspot-alpine-<version>-aarch64.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
sync
```
Writing to the wrong device destroys that disk, so check `lsblk` twice.

## Credits

- SVXDash is made by Bjorne Jonsen, SA7AUX. The dashboard is written from scratch for SvxLink.
- The project is inspired by [Pi-Star](https://www.pistar.uk) by Andy Taylor, MW0MWZ. SVXDash has its own design, contains no code from Pi-Star and is not affiliated with it.
- [SvxLink](https://github.com/sm0svx/svxlink) is made by Tobias Blomberg, SM0SVX. It is free software (GPL) and is built unchanged; the source of every version is next to it under Releases. Its sounds, [English](https://github.com/sm0svx/svxlink-sounds-en_US-heather) and [Swedish](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin), are also free (GPL) and are `svxlink-sounds` here.
- [RF.Guru](https://shop.rf.guru) makes the SVXSpot board. The files in [scripts](scripts) are based on his [Analog-HotSPOT-SVXLink](https://github.com/Guru-RF/Analog-HotSPOT-SVXLink) and, like it, are under the GPL 3 ([licence](scripts/COPYING)). They are the source of what the updates put on a node.
- The program `sa818` is made by Fred, W6BSD, and extended here.
