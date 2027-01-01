# Languages and voices

**English** · [Svenska](#språk-och-röster)

Language is the text in the dashboard. Voice is what SvxLink says on the air. They are chosen separately, both on the page **Appearance**, in the menu **Node**. The same guide is in SVXDash under **Help → Languages and voices**. It is written for SVXDash 2027.01.01.16 or newer.

## Translate the dashboard

1. On the page Appearance, under Language, press Download template. The file lang_template.json is saved on your computer, usually in the folder Downloads.
2. Open the file in a simple text editor, such as Notepad on Windows. Do not use Word, which changes the quotation marks.
3. Every line has the same English text twice. Leave the left one alone, and write your translation in the right one, between the quotation marks. Keep the comma at the end of the line.
4. Keep marks such as {0}: the node puts a number or a name there.
5. At _name, write what the language is called, for example Suomi.
6. Save the file. Its name must still end with .json.
7. Back on the page Appearance, under Language, press Add. Choose the part of the world, the country and language, and your file. Press Upload.
8. Mark the language in the list and press Use.

A line before and after, here in Finnish:

```
"Callsign": "Callsign",
"Callsign": "Kutsumerkki",
```

To change a translation later, mark it in the list, press Edit and then Download. Change the file and upload it again.

If the node says that the file is not valid JSON, a quotation mark or a comma is missing on one of the lines you changed.

You need not translate everything at once. What is missing is shown in English.

## Get a voice that is ready

1. Press the name of the voice. The file is downloaded. Do not unpack it.
2. On the page Appearance, under Voice of SvxLink, choose Add.
3. Choose the country and language, choose the file and press Upload.
4. Mark the voice in the list and press Use.

| Voice | Made by | Licence |
|---|---|---|
| [English (US), Heather](https://github.com/sa7aux/svxdash/releases/download/voices/en_US.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-en_US-heather) | GPL-2.0 |
| [English (US), Laura](https://github.com/sa7aux/svxdash/releases/download/voices/en_US-laura.zip) | [OpenRepeater](https://github.com/OpenRepeater/svxlink-sounds-en_US-laura) | GPL-2.0 |
| [Italian, Chiara](https://github.com/sa7aux/svxdash/releases/download/voices/it_IT.zip) | [dl1hrc](https://github.com/dl1hrc/svxlink-sounds-it_IT-chiara) | Free to use for SvxLink users |
| [Portuguese](https://github.com/sa7aux/svxdash/releases/download/voices/pt_PT.zip) | [HamTetra-CT](https://github.com/HamTetra-CT/svxlink-pt_PT) | GPL-3.0 |
| [Russian, Milana](https://github.com/sa7aux/svxdash/releases/download/voices/ru_RU.zip) | [circool](https://github.com/circool/svxlink-sounds-ru_RU-milana) | MIT |
| [Swedish, Elin](https://github.com/sa7aux/svxdash/releases/download/voices/sv_SE.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin) | GPL-2.0 |

English (Heather) and Swedish are on the node already.

## More voices, from those who made them

Each has its own terms on its page. Open the page, press the green button **Code** and choose **Download ZIP**. Then do as above.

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

## Use your own sounds

1. To change a voice you have: on the page Appearance, mark it, press Edit and then Download. To make a new voice: press Download template under Voice of SvxLink, which gives you the English sounds to start from.
2. Unpack the file and replace the sounds you want. Keep the names of the folders and files.
3. Make a ZIP file of the folder. In Windows: right-click the folder and choose to compress it to a ZIP file. For a voice you have, it may hold only the sounds you have changed, in their folders.
4. Upload the file: press Edit for a voice you have, or Add for a new one and choose its country and language.

Record as WAV, for example with Audacity. The node makes it the kind SvxLink needs: 16 kHz, 16 bits, mono. MP3 cannot be used.

---

# Språk och röster

[English](#languages-and-voices) · **Svenska**

Språk är texten i dashboarden. Röst är det som SvxLink säger i luften. De väljs var för sig, båda på sidan **Utseende**, i menyn **Nod**. Samma guide finns i SVXDash under **Hjälp → Språk och röster**. Den är skriven för SVXDash 2027.01.01.16 eller nyare.

## Översätt dashboarden

1. Tryck på Ladda ner mall på sidan Utseende, under Språk. Filen lang_template.json sparas på din dator, oftast i mappen Hämtade filer.
2. Öppna filen i en enkel textredigerare, till exempel Anteckningar i Windows. Använd inte Word, som ändrar citattecknen.
3. Varje rad har samma engelska text två gånger. Låt den vänstra vara och skriv din översättning i den högra, mellan citattecknen. Behåll kommatecknet i slutet av raden.
4. Behåll tecken som {0}: där sätter noden in ett tal eller ett namn.
5. Vid _name skriver du vad språket heter, till exempel Suomi.
6. Spara filen. Namnet måste fortfarande sluta på .json.
7. Gå tillbaka till sidan Utseende och tryck på Lägg till under Språk. Välj världsdel, land och språk och din fil. Tryck på Ladda upp.
8. Markera språket i listan och tryck på Använd.

En rad före och efter, här på finska:

```
"Callsign": "Callsign",
"Callsign": "Kutsumerkki",
```

Vill du ändra en översättning senare markerar du den i listan, trycker på Ändra och sedan Ladda ner. Ändra i filen och ladda upp den igen.

Säger noden att filen inte är giltig JSON saknas ett citattecken eller ett kommatecken på någon av raderna du har ändrat.

Du behöver inte översätta allt på en gång. Det som saknas visas på engelska.

## Hämta en färdig röst

1. Tryck på röstens namn. Filen laddas ner. Packa inte upp den.
2. På sidan Utseende, under SvxLinks röst, väljer du Lägg till.
3. Välj land och språk, välj filen och tryck på Ladda upp.
4. Markera rösten i listan och tryck på Använd.

| Röst | Gjord av | Licens |
|---|---|---|
| [Engelska (USA), Heather](https://github.com/sa7aux/svxdash/releases/download/voices/en_US.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-en_US-heather) | GPL-2.0 |
| [Engelska (USA), Laura](https://github.com/sa7aux/svxdash/releases/download/voices/en_US-laura.zip) | [OpenRepeater](https://github.com/OpenRepeater/svxlink-sounds-en_US-laura) | GPL-2.0 |
| [Italienska, Chiara](https://github.com/sa7aux/svxdash/releases/download/voices/it_IT.zip) | [dl1hrc](https://github.com/dl1hrc/svxlink-sounds-it_IT-chiara) | Free to use for SvxLink users |
| [Portugisiska](https://github.com/sa7aux/svxdash/releases/download/voices/pt_PT.zip) | [HamTetra-CT](https://github.com/HamTetra-CT/svxlink-pt_PT) | GPL-3.0 |
| [Ryska, Milana](https://github.com/sa7aux/svxdash/releases/download/voices/ru_RU.zip) | [circool](https://github.com/circool/svxlink-sounds-ru_RU-milana) | MIT |
| [Svenska, Elin](https://github.com/sa7aux/svxdash/releases/download/voices/sv_SE.zip) | [sm0svx](https://github.com/sm0svx/svxlink-sounds-sv_SE-elin) | GPL-2.0 |

Engelska (Heather) och svenska finns redan på noden.

## Fler röster, hos dem som har gjort dem

Var och en har egna villkor på sin sida. Öppna sidan, tryck på den gröna knappen **Code** och välj **Download ZIP**. Gör sedan som ovan.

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

## Använd egna ljud

1. Ändra en röst du har: markera den på sidan Utseende, tryck på Ändra och sedan Ladda ner. Göra en ny röst: tryck på Ladda ner mall under SvxLinks röst, så får du de engelska ljuden att utgå från.
2. Packa upp filen och byt ut de ljud du vill. Behåll namnen på mapparna och filerna.
3. Gör en ZIP-fil av mappen. I Windows: högerklicka på mappen och välj att komprimera den till en ZIP-fil. För en röst du har räcker det med ljuden du har ändrat, i sina mappar.
4. Ladda upp filen: tryck på Ändra för en röst du har, eller Lägg till för en ny och välj land och språk.

Spela in som WAV, till exempel med Audacity. Noden gör om ljudet till det slag SvxLink behöver: 16 kHz, 16 bitar, mono. MP3 går inte att använda.
