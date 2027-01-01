# SVXDash

**English** · [Svenska](#svxdash-svenska)

SvxLink on Alpine Linux for the Raspberry Pi, with a web dashboard. Write one card, power it on, and set it up in your browser.

## Install, step by step

You need: a Raspberry Pi, the SVXSpot radio board, a microSD card (8 GB or larger), and a card reader for your computer.

The image is small (about 1.8 GB) and **grows to fill the whole card by itself** the first time the Pi starts — you do not have to resize anything.

**1. Download the image.** Go to [Releases](../../releases) and download the file named

> `svxdash-alpine-<version>-aarch64.img.xz`

(the newest version). You do not need to unzip it. The `.sha256` file next to it is only to check the download if you want to.

**2. Write it to the card.** The easiest way, on Windows, macOS or Linux, is **Raspberry Pi Imager** — download it from <https://www.raspberrypi.com/software/>:

   1. Put the card in the reader.
   2. Open Raspberry Pi Imager.
   3. **Choose device** → your Raspberry Pi model (or skip it).
   4. **Choose OS** → scroll to the bottom → **Use custom** → pick the `svxdash-alpine-…img.xz` file you downloaded.
   5. **Choose storage** → your card. *(Be careful to pick the card, not your own hard drive.)*
   6. **Next**. If it asks about OS customisation, choose **No, write as it is / Edit settings → nothing** — do not change anything.
   7. **Write** and wait. Done.

   Prefer something else? **balenaEtcher** (<https://etcher.balena.io/>) works the same way: *Flash from file* → the `.img.xz` → *Select target* (your card) → *Flash*. On Linux you can also use `dd` — see the end of this file.

**3. First start.**

   1. Take the card out of the reader, put it in the Raspberry Pi, connect the SVXSpot board, and plug in power.
   2. Wait a minute or two the first time — it grows the card and gets ready.
   3. On a computer or phone **on the same network**, open the node in a browser: try **`https://svxdash/`**, or the IP address your router shows for the new device.
   4. Your browser will warn that the certificate is not trusted (that is normal — the node makes its own). Click **Advanced → continue** to the page.
   5. Log in: user **`svxlink`**, password **`raspberry`**.

**4. Set it up.** Accept the terms, then follow **Quick setup** — it walks you through, one step at a time:

   language → keyboard → network and node name → **your own new password** → time zone → the radio → your station and reflector (**your callsign**).

   Press **Finish** on the last step. The node restarts by itself, and after a minute it is running and connects to the reflector.

> If your callsign is brand new to the reflector, it may wait until the reflector's owner approves its certificate — it connects by itself once that is done.

That is it. Later you can open the dashboard any time to change settings, watch who is on air, update the software (**Admin → Updates**), or add more dashboard logins (**Security**). SSH has the same login as the dashboard: user `svxlink` and the password you chose.

## Voices in other languages

The voice is what SvxLink says on the air. English and Swedish are on the node already.

**[Step by step: get a voice, use your own sounds, or translate the dashboard](LANGUAGES.md)**

**Ready to use.** Press the name to download the file. Do not unpack it. Upload it in the dashboard on the page **Appearance**, under **Voice of SvxLink**.

| Voice | Made by | Licence |
|---|---|---|
| [English (US), Heather](https://github.com/sa7aux/svxdash/releases/download/voices/en_US.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-en_US-heather) | GPL-2.0 |
| [English (US), Laura](https://github.com/sa7aux/svxdash/releases/download/voices/en_US-laura.zip) | [OpenRepeater](https://github.com/OpenRepeater/svxlink-sounds-en_US-laura) | GPL-2.0 |
| [Italian, Chiara](https://github.com/sa7aux/svxdash/releases/download/voices/it_IT.zip) | [dl1hrc](https://github.com/dl1hrc/svxlink-sounds-it_IT-chiara) | Free to use for SvxLink users |
| [Portuguese](https://github.com/sa7aux/svxdash/releases/download/voices/pt_PT.zip) | [HamTetra-CT](https://github.com/HamTetra-CT/svxlink-pt_PT) | GPL-3.0 |
| [Russian, Milana](https://github.com/sa7aux/svxdash/releases/download/voices/ru_RU.zip) | [circool](https://github.com/circool/svxlink-sounds-ru_RU-milana) | MIT |
| [Swedish, Elin](https://github.com/sa7aux/svxdash/releases/download/voices/sv_SE.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin) | GPL-2.0 |

**More voices.** These are on the pages of those who made them, and their terms apply. Press **Code → Download ZIP** there and upload the file as it is. This needs SVXDash 2027.01.01.13 or newer.

| Voice | Code | Licence |
|---|---|---|
| [Brazilian Portuguese, few sounds](https://github.com/py1tcm/svxlink-sounds-pt_BR-Francisca) | `pt_BR` | none stated |
| [English (Australia), Natasha](https://github.com/f5vmr/en_AU) | `en_AU` | GPL-2.0 |
| [French, Agnès](https://github.com/F8ASB/fr_FR_Agnes) | `fr_FR` | none stated |
| [French, Canada](https://github.com/RadioamateursduFjord/svxlink-sounds-qc_QC) | `fr_CA` | none stated |
| [German, Kerryl](https://github.com/SP0DZ/hotspot.fm-germany.sounds) | `de_DE` | restricted, the maker asks for a QSL card |
| [German, Petra](https://github.com/dl1hrc/svxlink-sounds-de_DE-petra) | `de_DE` | only if you own Linguatec Voice Reader |
| [Italian](https://github.com/IU4QRW/svxlink-sounds-it_IT) | `it_IT` | none stated |
| [Polish](https://github.com/f5vmr/pl_PL) | `pl_PL` | none stated |
| [Slovenian](https://github.com/s58DB/svxlink-sounds-sl_SI-16k-18.03.1) | `sl_SI` | none stated |
| [Spanish, EA5GVK](https://github.com/ea5gvk/es_ES) | `es_ES` | none stated |

Do you know of a voice that is missing? Tell us under [Issues](../../issues).

## EchoLink

**[Step by step: turn it on, forward the ports, and what to do behind CGNAT](ECHOLINK.md)**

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
xzcat svxdash-alpine-<version>-aarch64.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
sync
```
Writing to the wrong device destroys that disk, so check `lsblk` twice.

## Credits

- SVXDash is made by Bjorne Jonsen, SA7AUX. The dashboard is written from scratch for SvxLink.
- The project is inspired by [Pi-Star](https://www.pistar.uk) by Andy Taylor, MW0MWZ. SVXDash has its own design, contains no code from Pi-Star and is not affiliated with it.
- [SvxLink](https://github.com/sm0svx/svxlink) is made by Tobias Blomberg, SM0SVX. It is free software (GPL) and is built unchanged; the source of every version is next to it under Releases. Its sounds, [English](https://github.com/sm0svx/svxlink-sounds-en_US-heather) and [Swedish](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin), are also free (GPL) and are `svxlink-sounds` here.
- [RF.Guru](https://shop.rf.guru) makes the SVXSpot board. The files in [scripts](scripts) are based on his [Analog-HotSPOT-SVXLink](https://github.com/Guru-RF/Analog-HotSPOT-SVXLink) and, like it, are under the GPL 3 ([licence](scripts/COPYING)). They are the source of what the updates put on a node.
- The program `sa818` is made by Fred, W6BSD, and extended here.

---

# SVXDash (svenska)

[English](#svxdash) · **Svenska**

SvxLink på Alpine Linux för Raspberry Pi, med en webbdashboard. Skriv ett kort, slå på strömmen och ställ in allt i webbläsaren.

## Installation, steg för steg

Du behöver: en Raspberry Pi, SVXSpot-radiokortet, ett microSD-kort (8 GB eller större) och en kortläsare till datorn.

Imagen är liten (cirka 1,8 GB) och **växer till att fylla hela kortet av sig själv** första gången Pi:n startar — du behöver inte ändra någon partitionsstorlek.

**1. Ladda ner imagen.** Gå till [Releases](../../releases) och ladda ner filen som heter

> `svxdash-alpine-<version>-aarch64.img.xz`

(den nyaste versionen). Du behöver inte packa upp den. Filen `.sha256` bredvid är bara till för att kontrollera nedladdningen om du vill.

**2. Skriv den till kortet.** Enklaste sättet, på Windows, macOS eller Linux, är **Raspberry Pi Imager** — ladda ner den från <https://www.raspberrypi.com/software/>:

   1. Sätt i kortet i kortläsaren.
   2. Öppna Raspberry Pi Imager.
   3. **Choose device** → din Raspberry Pi-modell (eller hoppa över).
   4. **Choose OS** → scrolla längst ner → **Use custom** → välj filen `svxdash-alpine-…img.xz` du laddade ner.
   5. **Choose storage** → ditt kort. *(Var noga med att välja kortet, inte din egen hårddisk.)*
   6. **Next**. Om den frågar om OS-anpassning, välj **No, write as it is / Edit settings → ingenting** — ändra ingenting.
   7. **Write** och vänta. Klart.

   Vill du hellre använda något annat? **balenaEtcher** (<https://etcher.balena.io/>) funkar likadant: *Flash from file* → `.img.xz`-filen → *Select target* (ditt kort) → *Flash*. På Linux kan du även använda `dd` — se slutet av filen.

**3. Första starten.**

   1. Ta ut kortet ur läsaren, sätt det i Raspberry Pi:n, anslut SVXSpot-kortet och sätt i strömmen.
   2. Vänta en minut eller två första gången — den växer kortet och gör sig klar.
   3. På en dator eller telefon **i samma nätverk**, öppna noden i en webbläsare: prova **`https://svxdash/`**, eller IP-adressen som din router visar för den nya enheten.
   4. Webbläsaren varnar för att certifikatet inte är betrott (det är normalt — noden gör sitt eget). Klicka **Avancerat → fortsätt** till sidan.
   5. Logga in: användare **`svxlink`**, lösenord **`raspberry`**.

**4. Ställ in den.** Godkänn villkoren och följ sedan **Quick setup** — den leder dig igenom, ett steg i taget:

   språk → tangentbord → nätverk och nodnamn → **ditt eget nya lösenord** → tidszon → radion → din station och reflektor (**din anropssignal**).

   Tryck **Finish** på sista steget. Noden startar om av sig själv, och efter en minut är den igång och ansluter till reflektorn.

> Om din anropssignal är helt ny för reflektorn kan den vänta tills reflektorns ägare godkänner dess certifikat — den ansluter av sig själv när det är gjort.

Det var allt. Sedan kan du öppna dashboarden när som helst för att ändra inställningar, se vilka som är på luften, uppdatera mjukvaran (**Admin → Updates**), lägga till fler dashboard-inloggningar eller slå på SSH (**Security**).

## Röster på andra språk

Rösten är det som SvxLink säger i luften. Engelska och svenska finns redan på noden.

**[Steg för steg: hämta en röst, använd egna ljud eller översätt dashboarden](LANGUAGES.md#språk-och-röster)**

**Färdiga att använda.** Tryck på namnet för att ladda ner filen. Packa inte upp den. Ladda upp den i dashboarden på sidan **Utseende**, under **SvxLinks röst**.

| Röst | Gjord av | Licens |
|---|---|---|
| [Engelska (USA), Heather](https://github.com/sa7aux/svxdash/releases/download/voices/en_US.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-en_US-heather) | GPL-2.0 |
| [Engelska (USA), Laura](https://github.com/sa7aux/svxdash/releases/download/voices/en_US-laura.zip) | [OpenRepeater](https://github.com/OpenRepeater/svxlink-sounds-en_US-laura) | GPL-2.0 |
| [Italienska, Chiara](https://github.com/sa7aux/svxdash/releases/download/voices/it_IT.zip) | [dl1hrc](https://github.com/dl1hrc/svxlink-sounds-it_IT-chiara) | Free to use for SvxLink users |
| [Portugisiska](https://github.com/sa7aux/svxdash/releases/download/voices/pt_PT.zip) | [HamTetra-CT](https://github.com/HamTetra-CT/svxlink-pt_PT) | GPL-3.0 |
| [Ryska, Milana](https://github.com/sa7aux/svxdash/releases/download/voices/ru_RU.zip) | [circool](https://github.com/circool/svxlink-sounds-ru_RU-milana) | MIT |
| [Svenska, Elin](https://github.com/sa7aux/svxdash/releases/download/voices/sv_SE.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin) | GPL-2.0 |

**Fler röster.** De här ligger hos dem som har gjort dem, och deras villkor gäller. Tryck på **Code → Download ZIP** där och ladda upp filen som den är. Det kräver SVXDash 2027.01.01.13 eller nyare.

| Röst | Kod | Licens |
|---|---|---|
| [Brasiliansk portugisiska, få ljud](https://github.com/py1tcm/svxlink-sounds-pt_BR-Francisca) | `pt_BR` | ingen angiven |
| [Engelska (Australien), Natasha](https://github.com/f5vmr/en_AU) | `en_AU` | GPL-2.0 |
| [Franska, Agnès](https://github.com/F8ASB/fr_FR_Agnes) | `fr_FR` | ingen angiven |
| [Franska, Kanada](https://github.com/RadioamateursduFjord/svxlink-sounds-qc_QC) | `fr_CA` | ingen angiven |
| [Tyska, Kerryl](https://github.com/SP0DZ/hotspot.fm-germany.sounds) | `de_DE` | begränsad, den som gjort den vill ha ett QSL-kort |
| [Tyska, Petra](https://github.com/dl1hrc/svxlink-sounds-de_DE-petra) | `de_DE` | bara om du har köpt Linguatec Voice Reader |
| [Italienska](https://github.com/IU4QRW/svxlink-sounds-it_IT) | `it_IT` | ingen angiven |
| [Polska](https://github.com/f5vmr/pl_PL) | `pl_PL` | ingen angiven |
| [Slovenska](https://github.com/s58DB/svxlink-sounds-sl_SI-16k-18.03.1) | `sl_SI` | ingen angiven |
| [Spanska, EA5GVK](https://github.com/ea5gvk/es_ES) | `es_ES` | ingen angiven |

Känner du till en röst som saknas? Berätta under [Issues](../../issues).

## EchoLink

**[Steg för steg: slå på det, vidarebefordra portarna, och vad du gör bakom CGNAT](ECHOLINK.md#echolink-steg-för-steg)**

## Så fungerar uppdateringar

En nod kollar här av sig själv. När det finns en ny version visas den under **Admin → Updates**, och du installerar den med ett klick. Om en ny version inte startar går noden automatiskt tillbaka till den förra.

- `latest` talar om för noderna vilken version som är nyast.
- `svxlink-v3.25` gör samma sak för SvxLink, för noder med Alpine 3.25. SvxLink skickas färdigbyggt, och en nod hämtar bara de filer som har ändrats.
- Varje version, och varje image, finns under [Releases](../../releases).

Uppdateringsfilerna är signerade och krypterade, och är bara användbara för en SVXDash-nod.

## Skriva kortet med `dd` (Linux, avancerat)

```sh
# ta först reda på kortets enhet (t.ex. /dev/sdX eller /dev/mmcblk0) och var helt säker på att det är kortet
lsblk
xzcat svxdash-alpine-<version>-aarch64.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
sync
```
Att skriva till fel enhet förstör den disken, så kontrollera `lsblk` två gånger.

## Tack

- SVXDash är gjord av Bjorne Jonsen, SA7AUX. Dashboarden är skriven från grunden för SvxLink.
- Projektet är inspirerat av [Pi-Star](https://www.pistar.uk) av Andy Taylor, MW0MWZ. SVXDash har sin egen design, innehåller ingen kod från Pi-Star och är inte kopplat till det.
- [SvxLink](https://github.com/sm0svx/svxlink) är gjort av Tobias Blomberg, SM0SVX. Det är fri mjukvara (GPL) och byggs oförändrat; källkoden till varje version ligger bredvid den under Releases. Dess ljud, [engelska](https://github.com/sm0svx/svxlink-sounds-en_US-heather) och [svenska](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin), är också fria (GPL) och heter `svxlink-sounds` här.
- [RF.Guru](https://shop.rf.guru) gör SVXSpot-kortet. Filerna i [scripts](scripts) bygger på hans [Analog-HotSPOT-SVXLink](https://github.com/Guru-RF/Analog-HotSPOT-SVXLink) och är, precis som den, under GPL 3 ([licens](scripts/COPYING)). De är källan till det som uppdateringarna lägger på en nod.
- Programmet `sa818` är gjort av Fred, W6BSD, och utökat här.
