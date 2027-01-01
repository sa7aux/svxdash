# EchoLink, step by step

**English** · [Svenska](#echolink-steg-för-steg)

The same guide is in SVXDash under **Help → EchoLink, step by step**. It is written for SVXDash 2027.01.01.19 or newer.

## Turn on EchoLink

You need a callsign that EchoLink has approved for a node. It ends with -L for a simplex node or -R for a repeater. EchoLink must approve it first, and that can take a day or two.

[Get a callsign approved at echolink.org](https://www.echolink.org/validation/)

1. On the page Station and talkgroups, under Modules, tick EchoLink.
2. Fill in the callsign, the password, your name and the location.
3. Press Save and use. The firewall of the node opens for EchoLink by itself.
4. Look at the first page. At EchoLink it says Connected when the node is logged in.

Connected means that the node is logged in. For others to be able to call you, the internet must also find its way in to the node. That is what the rest is about.

## Which kind of internet do you have?

**EchoLink needs a real public IP address (WAN). Port forwarding works only with one. If your address starts with 100.64 to 100.127, it is CGNAT and port forwarding does not work at all.**

1. Log in to your router and find its address on the internet. It is often called WAN, Internet or external IP.
2. Compare it with the table.

| The address in the router | What it means |
|---|---|
| 100.64 to 100.127 at the start | CGNAT: you share an address with others. Port forwarding does not work. |
| 192.168, 10 or 172.16 to 172.31 at the start | There is another router before yours, at home or at your internet provider. |
| Any other address | Usually an address of your own. Port forwarding works. |

To be sure, search the web for: what is my IP. If that address is not the same as the one in the router, you do not have an address of your own.

## Your own address

1. Find the address of the node on the page Network, for example 192.168.1.50.
2. In the router, make the node keep that address. It is often called DHCP reservation or static lease.
3. In the router, find port forwarding. It may also be called virtual server or NAT.
4. Forward UDP 5198 and UDP 5199 to the address of the node. Choose UDP, not TCP.
5. Save, and test as below.

Forward only these two ports. Never forward 80, 443 or 22: then the whole internet reaches the login of the node.

With two routers after each other, forward in both: from the first to the second, and from the second to the node.

Only one EchoLink node works at each address on the internet. Two nodes at home cannot both use EchoLink.

## CGNAT (100.64–100.127)

This is common with mobile broadband, satellite and some fibre. You share the address with other customers, and the way in is at your internet provider. So nothing you set in your own router helps.

You can often call others, but many cannot call you. This is what you can do:

1. Ask your internet provider for a public IP address of your own. Some give it for free, others charge a little. Then forward the ports as above. This is the best way.
2. Or use a VPN in your router that gives you a public address of your own and can forward ports. Ask for both before you pay.
3. Or use an EchoLink proxy of your own, at a friend who has a public address. In the SVX editor, choose EchoLink, tick PROXY_SERVER, PROXY_PORT and PROXY_PASSWORD, and fill them in.

Do not use the public EchoLink proxies for a node. EchoLink asks owners of -L and -R nodes not to.

[What EchoLink says about internet providers and CGNAT](https://www.echolink.org/isps.htm)

## Without a router

If the node itself has a public address, there is nothing to forward. The firewall of the node opens for EchoLink, and everything else is closed from the internet.

But then you cannot reach the dashboard over that connection either. A router between is easier and safer, and the node can stay on your home network.

## Test that it works

1. Key 2# and then 9999# on the radio, or write it on the first page and press Send DTMF. The node calls the test server of EchoLink.
2. Say something. The test server repeats it. Key # to hang up.
3. Ask a friend to call your node from the EchoLink app, on mobile data and not on your own network. The first page then shows the callsign.

[EchoLink also has a test page for routers](https://www.echolink.org/pingTest.jsp)

| What you see | What to do |
|---|---|
| Not connected on the first page | Check the callsign and the password, and that the callsign is approved. |
| You can call others, but they cannot call you | The ports are not forwarded, they go to the wrong address, or you have CGNAT. |
| It worked before, but not any more | The node may have got a new address from the router. Look on the page Network. |

# EchoLink, steg för steg

[English](#echolink-step-by-step) · **Svenska**

Samma guide finns i SVXDash under **Hjälp → EchoLink, steg för steg**. Den är skriven för SVXDash 2027.01.01.19 eller nyare.

## Slå på EchoLink

Du behöver en anropssignal som EchoLink har godkänt för en nod. Den slutar med -L för en simplexnod eller -R för en repeater. EchoLink måste godkänna den först, och det kan ta någon dag.

[Få en anropssignal godkänd på echolink.org](https://www.echolink.org/validation/)

1. Bocka för EchoLink på sidan Station och talgrupper, under Moduler.
2. Fyll i anropssignal, lösenord, ditt namn och plats.
3. Tryck på Spara och använd. Nodens brandvägg öppnar för EchoLink av sig själv.
4. Titta på första sidan. Vid EchoLink står det Ansluten när noden är inloggad.

Ansluten betyder att noden är inloggad. För att andra ska kunna anropa dig måste internet också hitta in till noden. Det är vad resten handlar om.

## Vilken sorts internet har du?

**EchoLink kräver en riktig publik IP-adress (WAN). Portvidarebefordran fungerar bara med en sådan. Börjar din adress på 100.64 till 100.127 är det CGNAT, och då fungerar portvidarebefordran inte alls.**

1. Logga in i din router och leta upp dess adress mot internet. Den kallas ofta WAN, Internet eller extern IP.
2. Jämför den med tabellen.

| Adressen i routern | Vad det betyder |
|---|---|
| Börjar på 100.64 till 100.127 | CGNAT: du delar adress med andra. Portvidarebefordran fungerar inte. |
| Börjar på 192.168, 10 eller 172.16 till 172.31 | Det sitter en router till före din, hemma eller hos din internetleverantör. |
| Någon annan adress | Oftast en egen adress. Portvidarebefordran fungerar. |

Vill du vara säker, sök på webben efter: vad är min IP. Är den adressen inte samma som i routern har du ingen egen adress.

## Egen adress

1. Leta upp nodens adress på sidan Nätverk, till exempel 192.168.1.50.
2. Ställ in i routern att noden alltid får den adressen. Det kallas ofta DHCP-reservation eller fast adress.
3. Leta upp portvidarebefordran i routern. Det kan också heta port forwarding, virtuell server eller NAT.
4. Vidarebefordra UDP 5198 och UDP 5199 till nodens adress. Välj UDP, inte TCP.
5. Spara, och prova enligt nedan.

Vidarebefordra bara de här två portarna. Vidarebefordra aldrig 80, 443 eller 22: då når hela internet nodens inloggning.

Har du två routrar efter varandra måste du vidarebefordra i båda: från den första till den andra, och från den andra till noden.

Det fungerar bara med en EchoLink-nod per adress på internet. Två noder hemma kan inte använda EchoLink samtidigt.

## CGNAT (100.64–100.127)

Det är vanligt med mobilt bredband, satellit och viss fiber. Du delar adressen med andra kunder, och vägen in finns hos din internetleverantör. Därför hjälper inget du ställer in i din egen router.

Du kan ofta anropa andra, men många kan inte anropa dig. Det här kan du göra:

1. Be din internetleverantör om en egen publik IP-adress. Vissa ger det gratis, andra tar lite betalt. Vidarebefordra sedan portarna som ovan. Det är det bästa sättet.
2. Eller använd en VPN i din router som ger dig en egen publik adress och kan vidarebefordra portar. Fråga efter båda delarna innan du betalar.
3. Eller använd en egen EchoLink-proxy, hos en vän som har en publik adress. Välj EchoLink i SVX-editorn, bocka för PROXY_SERVER, PROXY_PORT och PROXY_PASSWORD och fyll i dem.

Använd inte de öppna EchoLink-proxyservrarna till en nod. EchoLink ber dem som har -L- och -R-noder att låta bli.

[Vad EchoLink säger om internetleverantörer och CGNAT](https://www.echolink.org/isps.htm)

## Utan router

Har noden själv en publik adress finns det inget att vidarebefordra. Nodens brandvägg öppnar för EchoLink, och allt annat är stängt från internet.

Men då når du inte heller dashboarden den vägen. En router emellan är enklare och säkrare, och noden kan vara kvar på ditt hemmanät.

## Prova att det fungerar

1. Slå 2# och sedan 9999# på radion, eller skriv det på första sidan och tryck på Skicka DTMF. Noden anropar EchoLinks testserver.
2. Säg något. Testservern upprepar det. Slå # för att lägga på.
3. Be en vän anropa din nod från EchoLink-appen, på mobildata och inte på ditt eget nät. Då visar första sidan anropssignalen.

[EchoLink har också en testsida för routrar](https://www.echolink.org/pingTest.jsp)

| Vad du ser | Vad du gör |
|---|---|
| Inte ansluten på första sidan | Kontrollera anropssignalen och lösenordet, och att signalen är godkänd. |
| Du kan anropa andra, men de kan inte anropa dig | Portarna är inte vidarebefordrade, de går till fel adress, eller så har du CGNAT. |
| Det fungerade förut, men inte längre | Noden kan ha fått en ny adress av routern. Titta på sidan Nätverk. |
