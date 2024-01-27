!! Bedankt dat je STEP met ons wilt testen. In dit document begeleiden we je in het 'installeren' en uitvoeren van STEP. Deze beta test heeft het doel de werking en het gebruiksgemak van de oplossing te valideren.

Eerst even een korte introductie, STEP is een oplossing van een groepje HU master studenten die het inmiddels 17 jaar oude Wii Balance Board gebruiken om 'center of pressure' (COP) data uit te lezen. Hiermee kunnen verschillende objectieve balansmetingen gedaan worden. Dit gaat als volgt:

Onderstaand staan de instructies via een filmpje en via text. We raden aan het filmpje even te kijken en vervolgens de text versie te gebruiken bij onduidelijkheden.

# Download:

[\[STEP_Beta.zip (398MB)\]](media_STEP%20Beta%20test%20instructies/pT4kEflVGVs-62-step_beta.zip)

# Instructie (video)

[\[https://www.loom.com/share/1b16cdadc0c649e5b675ae32c36e3941?sid=84d90ca8-6644-4bca-8632-6fa7b04e5c87\]](https://www.loom.com/share/1b16cdadc0c649e5b675ae32c36e3941?sid=84d90ca8-6644-4bca-8632-6fa7b04e5c87)

# Instructie (text)

## Voorbereiding

Als het goed is heb je inmiddels het volgende van ons ontvangen:

-   [ ] Balance board met 4 oplaadbare AA batterijen
-   [ ] STEP dongle
-   [ ] Mapje met daarin geprinte instructies en foutrapportage formulieren

Voordat we het programma kunnen starten moeten we deze downloaden en uitpakken:

-   [ ] Download het programma via [deze](https://filesender.surf.nl/?s=download&token=cd8b6ece-54ed-435b-b1f8-07f4e106624c) link
-   [ ] Plaats het ZIP bestand op een gewenste locatie
-   [ ] Pak het ZIP bestand uit
-   [ ] (optioneel) maak een snelkoppeling en plaats deze op het bureaublad

Nu gaan we het programma de eerste keer starten

-   [ ] Navigeer naar het mapje (of snelkoppeling) met het \_STEP.exe \_bestand en dubbelclick om te starten. De eerste keer kan iets langer duren, dat ligt ook aan de machine waar het op uitgevoerd wordt.

!! '**Microsoft defender smart screen**' kan een waarschuwing geven: "niet gecontroleerd". Dit komt doordat wij geen 'erkende' maker van applicaties zijn en Windows ons niet herkent. Hiervoor zouden we veel geld moeten betalen, wat we nu niet hebben. lees er [hier](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) meer over.** klick op "meer info" en dan "toch uitvoeren"**.

![smartscreen.gif](media_STEP%20Beta%20test%20instructies/O7WbiLmQaJP5t5-smartscreen.gif)

Asl het goed is start nu het programma op en een 'terminal':

![image.png](media_STEP%20Beta%20test%20instructies/UlvVjHpBT5CQMr-image.png)

Omdat dit een beta versie is hebben we de terminal er bij gelaten. Je kan deze **minimaliseren** maar niet sluiten, dan sluit je het gehele programma af.

Sluit het programma, op naar de volgende stap: een test uitvoeren.

## Een test uitvoeren

We gaan nu een test uitvoeren. Allereerst bereiden we STEP voor:

-   [ ] sluit de dongle aan op een van de USB poorten van de PC/laptop waar het programma op gedraaid wordt.

-   [ ] Leg het balance board op een stevige ondergrond maximaal 5 meter van de dongle, dichter bij is beter.

-   [ ] ongeveer 30 seconden na het aansluiten van de dongle is deze gereed voor koppelen met het balance board. Dit doe je door op de knop te drukken/schoppen aan de voorzijde van het balance board:

    Het lampje op het balance board gaat nu knipperen en is verbonden met de dongle als deze stabiel blauw is.

    !! Het kan voorkomen dat de verbinding pas succesvol is na een paar keer proberen, dit is helaas een beperking van het balance board. Het helpt als de batterijen goed opgeladen zijn.

-   [ ] Start nu het programma (STEP.exe) op.

We gaan nu eerst controleren of de dongle goed aangesloten is en data levert. vervolgens vullen we wat test data in waarna we de opname kunnen starten:

-   [ ] Ga op het bord staan en kijk of het lampje groen wordt en de data in de grafieken word weergegeven. Als dit niet het geval is check dan het volgende:
    -   [ ] is de dongle aangesloten?
    -   [ ] Is de dongle al opgestart? 30 sec wachten na inpluggen!
    -   [ ] Is het balance board verbonden? Lampje moet constant blauw zijn.
    -   [ ] Is de juiste poort geselecteerd? (selectievakje naast lampje)
    -   [ ] Staat iemand op het balance board? (anders wordt er geen data geleverd)
-   [ ] Neem nu met de patient de gegevens door:
    -   [ ] selecteer de houding etc.
    -   [ ] genereer een geanonimiseerde streng of kopieer deze uit je eigen beheersysteem. Deze identificeert de patiënt, zodat je bijv. na een jaar de resultaten kan vergelijken.
    -   [ ] vul overige gegevens in.
-   [ ] Kies nu de duur van de opname: 30/60/90 seconden is het gebruikelijkste.
-   [ ] Klik op de 'record' knop om de opname te starten. Deze kleurt nu rood. Is dit niet het geval: kijk dan in de terminal voor de bijbehorende foutmelding.
-   [ ] Als de opname klaar is wordt de analyse knop beschikbaar. klik hierop als de opname goed gegaan is.
-   [ ] ga nu naar het hoofdstuk 'Een opname analyseren'

## Een opname inladen

Als je een eerdere opname weer wilt analyseren kan je een met het STEP programma gegenereerde excel openen:

-   [ ] ga naar het analyse tablad en klik op 'open'
-   [ ] Selecteer het gewenste bestand. Bijv. uit de map 'testrecordings'
-   [ ] Klik op open, het gewenste bestand word nu ingeladen.

!! Tip: gebruik deze functie om snel patiëntgegevens in te laden. Deze gegevens staan na het inladen namelijk ook bij het 'live' tablad, zo hoef je bijv. de identificatiestreng niet weer op te zoeken.

!! Mocht het inladen nou niet succesvol zijn, kijk dan in de terminal naar de reden waarom het niet gelukt is.

## Een opname analyseren

Nadat je een opname gemaakt hebt en op analyse geklikt hebt / een opname ingeladen hebt, kan je middels de grafieken en berekende variabelen de opname beoordelen. Onderstaand een korte introductie over de variabelen en wat deze meten:

### Mean Distance:

-   **Wat het meet**: De 'Mean Distance' (gemiddelde afstand) meet de gemiddelde afstand over alle gemeten punten in een dataset. In de context van bewegingsanalyse kan dit bijvoorbeeld de gemiddelde afstand zijn die een object of persoon aflegt over de tijd.
-   **Hoe het wordt gebruikt**: Deze waarde kan inzicht geven in de algemene omvang van de beweging of activiteit. Een hogere waarde duidt op grotere afstanden binnen de gemeten periode.

### RMS (Root Mean Square):

-   **Wat het meet**: RMS staat voor 'Root Mean Square' en is een statistische maat die de grootte van een variërende hoeveelheid meet. Het is een manier om zowel positieve als negatieve waarden te middelen en geeft een idee van de gemiddelde grootte.
-   **Hoe het wordt gebruikt**: In bewegingsanalyse kan de RMS gebruikt worden om de consistentie of stabiliteit van de beweging te beoordelen. Het is ook nuttig in signaalverwerking om de grootte van een variabel signaal te kwantificeren.

### Range:

-   **Wat het meet**: 'Range' meet het verschil tussen de hoogste en laagste waarde in een dataset. In bewegingsanalyse kan dit bijvoorbeeld het verschil zijn tussen de hoogste en laagste positie die een object of persoon bereikt.
-   **Hoe het wordt gebruikt**: De range geeft inzicht in de variabiliteit binnen de data. Een grote range wijst op een grote variatie in de gemeten waarden.

### Mean Velocity:

-   **Wat het meet**: 'Mean Velocity' (gemiddelde snelheid) meet de gemiddelde snelheid over een bepaalde periode. Dit kan bijvoorbeeld de gemiddelde snelheid zijn waarmee een object of persoon zich verplaatst.
-   **Hoe het wordt gebruikt**: Deze maat is essentieel om te begrijpen hoe snel een beweging plaatsvindt. Het kan gebruikt worden om prestaties te beoordelen of om verschillende opnames met elkaar te vergelijken.

### Entropy:

-   **Wat het meet**: 'Entropy' in data-analyse meet de mate van onvoorspelbaarheid of complexiteit in de dataset. Het is een concept uit de informatietheorie dat aangeeft hoe geordend of chaotisch een systeem is.
-   **Hoe het wordt gebruikt**: In de context van bewegingsanalyse kan entropy gebruikt worden om de complexiteit of de mate van regelmatigheid in de beweging te beoordelen. Een hoge entropy wijst op een meer complex of minder voorspelbaar patroon.

## Een opname opslaan

Met de knop 'save report' kan de (ingeladen) opname opgeslagen worden als Excel. Als u 'Contribute to research' aanvinkt, wordt de opname ook verstuurd naar de HU database. Deze data is extreem waardevol om in de toekomst analyses te doen om bijvoorbeeld het valrisico automatisch te kunnen voorspellen aan de hand van een opname. Extra belangrijk dat de ingevulde gegevens AVG-proof zijn.

# Cheat sheets

# FAQ (veelgestelde vragen)

### Q: Het balance board valt vaak uit.

A: Dit komt waarschijnlijk doordat de batterijen (bijna) leeg zijn. Laad ze op en kijk of het probleem dan verholpen is.

# Contact informatie

Mocht je er middels dit document niet uitkomen, kan je altijd contact opnemen met:

Timo Walraven

[timo.walraven@hu.nl](mailto:timo.walraven@hu.nl)

\+31 6 535 999 02

          