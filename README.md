15-12-2026
Typografie oefeningen en retrospect
--
In de deepdive hebben we nog extra geoefend met de typografie opdrachtjes van sprint 0. Ik heb er nog 2 gedaan die me misschien wel interessant leken om te gebruiken bij de muziek opdracht.

Rood VS blauw, handig voor diagonale opmaak
![Oefening_rood_VS_blauw](readme-images/Typografie_oefening_roodblauw.png)

Chess, handig voor gelaagde opmaak
![Oefening_chess](readme-images/Typografie_oefening_chess.png)

Ook heb ik mijn retrospect nog afgemaakt van afgelopen vrijdag want die had ik nog niet gedaan.

Rondje: sneeuwpop, zon, gezicht.

Vierkant: huis, schilderij, rubiks kubus.

Driehoek: sandwich, golf vlag, zeilboot.
![Retrospect_opwarmen](readme-images/Retrospect2_opwarmen.jpg)

Lettertypen: los, aan elkaar, vierkant.

Webdisgn: potloot en muis in een.

Privacy: slotje in vorm van schild met vingerafdruk.

![Retrospect_lettertype_en_iconen](readme-images/Retrospect2_Lettertypen_en_iconen.jpg)

Afnemende stijging komend van vorig blok. Na het uitvogelen van hoe ik het wilde maken begon ik achter te lopen door vermoeidheid (en door vermoeidheid minder motivatie). Daarna heb ik mezelf wel redelijk herpakt.
![Retrospect_grafiek](readme-images/Retrospect2_grafiek.jpg)

Scene van Cars als metafoor: in de film rijdt de vrachtwagen heel vermoeid op de weg en valt bijna in slaap (ik door vermoeidheid). 4 gepimpte auto's halen de vrachtwagen in en gaan een beetje met hem sollen (website afmaken, code, read-me bijhouden en alle feedback verwerken die mij beginnen in te halen waardoor ik achter lig).

De titel luidt: Vermoeid op weg.
![Retrospect_metafoor](readme-images/Retrospect2_metafoor.jpg)

14-12-2026
Typografie
--
We moeten een stukje van een lied visualiseren met behulp van typgrafie. Het stukje aan lyrics maak je dus op aan de hand van hoe het klinkt. Dit past goed bij mijn eigen idee (gevoel van album viualiseren). Ik heb toestemming gekregen om een liedje van Kanye West te gebruiken omdat mijn hele website daar over gaat.

Lied: No More Parties In LA

Lyrics:

Get money, money, money, money (all for the chance)

Big, big money, money, money, money (to be a star, nowhere seems to be too far)

And as far as real friends, tell all my cousins I love 'em

Even the one that stole the laptop, you dirty motherfucker

I just keep on lovin' you, baby

And there's no one else I know who can take your place

please, no more parties in LA (shake that body, body that party)

Please, baby, no more parties in LA, uh (shake that body, body that party)

We moesten een stuk met veel variatie doen. Dit fragment uit 8 regels bestaat uit 4 comleet anders klinkende stukjes (telkens 2 regels die bij elkaar horen). Binnen die stukjes is ook genoeg te doen met de typografie. Ik vond dit stuk dus echt heel erg cool voor deze opdracht.

schetsen:
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)
![.](readme-images/)

13-12-2026
feedback verwerken
--
Ik ben begonnen met het oplossen van de aanvinkvakjes die in het mdden zaten en niet links konden om een of andere reden. Zowel de vakjes als mijn invulvelden werden gestyled door dezelfde label tag. Hierdoor zaten de vakjes in een grid en die maakte het heel raar. Ik heb nu zowel de invulvelden als de aanvinkvakjes een eigen id gegeven en ze op die manier apart gestyled waardoor het nu klopt.

![Formulier_correct_uitlijnen](readme-images/Formulier_vakjes_links.png)

Daarna ben ik bezig geweest met de tekst links uitlijnen. Dit heb ik gedaan door de elementen in de header (mijn h1 en p) te alignen op de baseline ipv center. Vervolgens heb ik een margin toegevoegd (alleen wanneer scherm < 50 em is) die zowel links als rechts 25% in neemt. Dit zorgt dat de tekst in het midden zit en dat ook blijft als ik mn scherm smaller of breder maak. Als laatst heb ik voor de h1 en de p een clamp font-size toegevoegd zodat hij mee schaalt wanneer het scherm anders wordt.

![Tekst_links](readme-images/Tekst_links.png)

Na dat heb ik de random website knop snel aangepast door hem in display flex, column row te zetten en daarbij de a en h2 op te maken.

![Random_website_knop](readme-images/Random_website_knop.png)

tot slot heb ik nog wat testen gedaan:

W3C validator:

- Error: ik mag geen aria tags gebruiken in labels. Dit had ik gedaan om de invul velden duidelijker uit te leggen maar dit moet ik dus helaas weghalen. Ik had aria labels op bij mijn form invul velden en mij de light/dark mode knoppen.
- Warning: Mijn article bevat geen heading volgens de validator (de bak met albums). Dit komt omdat ik alleen afbeeldingen gebruik en geen tekst om headings op te gebruiken. Hier kan ik dus niks aan veranderen.
- Hint: Volgens de validator kon ik alle / bij sluittags weghalen omdat dat niet meer hoeft in moderne html maar die laat ik lekker staan allemaal.

De aria labels die ik nu weggehaald heb:
![Aria_labels_formulier](readme-images/Aria_labels_formulier.png)
![Aria_labels_light/dark](readme-images/Aria_labels_light_dark.png)

Screen-reader en toetsenbord:
Dit werkt prima. Alles is te bereiken en wordt voorgelezen. Helaas niet meer zo duidelijk als dat het was (in mijn mening) nu de aria labels weg zijn.

WCAG checklist:

- Ik heb nog horizontal scrolling wanneer het scherm te klein wordt. Ook op de telefoon heb je het een heel klein beetje maar als je een heel klein beetje uitzoomt is het weg en past alles gewoon. Ik weet nog niet hoe ik dit probleem verhelp met code.
- Het aanklikken van de albums is nog wel lastig op mobile. Hier hebben we het over gehad in het evaluatie gesprek. Ik ga ideeën bedenken hoe ik dat anders zou kunnen doen.
- Ik heb niet het a element gebruikt voor de link naar de doorklikpagina's, maar ik ben zelf van mening dat het de albums eerder knoppen zijn dan links.
- Ik heb geen skip link maar daar hebben we het over gehad in het evaluatie gesprek en voor mijn website is een skiplink niet heel relevant, omdat er geen groot menu is boven in mn scherm waar je helemaal doorheen moet. Je bent zowat gelijk op de content.
- Mijn album link/knoppen geven niet perse letterlijk aan dat ze de gebruiker naar een nieuwe pagina doorsturen maar ik zou niet weten hoe ik dat wel zou moeten doen.

11-12-2026
Sprint evaluatie
--
Ik had een gesprek met Barbara en een hulp student die mn code checkte. We hebben het gehad over de verandering van het uiterlijk van mijn website (nieuwe kleur en typografie) en wat ik van plan ben te gaan maken op mijn doorklikpagina (uitleg over desbetreffende album met opmaak van het gevoel dat het album geeft). Dit was de feedback van het gesprek:

- Tekst eventueel links uitlijnen ipv in het midden.
- Denk na over de toegankelijk van het hover effect. Weet je nog wat geselcteerd is nadat je wegkijkt? Is het mogelijk voor mensen met slechte motoriek? Het daadwerkelijk veranderen is niet verplicht maar laat zien dat je er over na gedacht heb.
- Maak het random tuintje gedeelte op.
- Zoek uit waarom de aanvinkvakjes niet links uitlijnen en fix het.
- maak de testen die we moesten doen van deze sprint.

Zelfevalatie formulier:
![Zelf_evaluatie_sprint_2](readme-images/Zelfevaluatie_sprint2.jpg)

10-12-2026
Nog harder aan de bak
--
Ik was het niet eens met de kleuren en de typografie van mijn website. Mattijs had me eerder wat tips gegeven over kleur en dat heb ik toegepast op mijn website. En wat ben ik blij dat ik dat gedaan heb. Het ziet er veel netter uit. Ook heeft de nieuwe typografie geholpen. Alles ziet er strakker en professioneler uit.

![Dark_mode_pagina](readme-images/Dark_mode_nieuw.png)
![Light_mode_pagina](readme-images/Light_mode_nieuw.png)

Ik heb daarna:

- gezorgd dat alles een focus had.
- geoefend met mijn screenreader.
- mijn code opgeruimd.
- een doorklikpagina toegevoegd.
- de lang tag toegevoegd om de reader engels te laten praten voor stukjes.
- aria labels toegevoegd voor verduidelijking bij sommige interactieve elementen.

Opruimen:
![Stuk_code_dat_weg_kon](readme-images/Code_opruimen.png)

9-12-2026
Hard aan de bak
--
Na een paar tips van Sanne aan het begin van de les ben ik heel erg hard gaan werken aan mijn website. Ik liep een beetje achter voor het eerst sinds dit blok en ik merkte gelijk dat alles veel lastiger was te volgen en mijn motivatie daalde. Ik moest dus vandaag echt goed aan de slag. Ik heb amper screenshots gemaakt van de veranderingen zelf maar een samenvatting maken kan ik wel:

- Opvul tekst toegevoegd zodat het scherm niet zo leeg is als ie wijd is.
- De gradient linear gemaakt voor diepte.
- Begin gemaakt aan het opmaken van het formulier. Ik had hierbij hulp nodig van de hulpstudenten omdat het formulier niet in het midden kwam (dit was uiteindelijk omdat de footer in de grid van de body stond).
- Light/darkmode rechts bovenin zetten via position fixed.

![Opvul_tekst](readme-images/Opvul_tekst.png)
![begin_formulier](readme-images/Begin_formulier.png)

In de extra les ben ik hier verder mee gegaan:

- Ik heb de light/darkmode nu ook opgemaakt.
- formulier opmaak afgemaakt.
- Wijdte van media tag aangepast om langer 1 kolom te houden zodat de platen niet te klein zijn. 2 kolommen nu vanaf 50em ipv 30em.
- Sanne heeft geholpen met de focus voor de animaties die niet werkte.

![Opmaak_light/dark](readme-images/Opmaak_light_dark.png)
![Opmaak_formulier](readme-images/Opmaak_formulier.png)

8-12-2026
Deepdive toegankelijkheid
--
In het practicum hebben we geoefend met contrast, focus en het correct benoemen van html elementen. Dit ging me allemaal goed af. Ik heb erg mijn best gedaan op de website zo lelijk mogelijk maken.

![Toegankelijkheid_deepdive](readme-images/Toegankelijkheid_deepdive.png)

7-12-2026
Bi-weekly en toegankelijkheid
--
Aantekeningen:

lang=en bij de album covers en kijken hoe het per woord gaat ipv per letter.

Bij de weekly geek hebben we gediscuseerd over invloed van de wet op het internet. Ons groepje had t over vrijheid bij bescherming tegen desinformatie

![Bi-weekly2](readme-images/Bi-weekly2.jpg)
![Bi-weekly2_2](readme-images/Bi-weekly2_2.jpg)

Ook heb ik mijn website gecheckt op toegankelijkheid. Dingen die opvielen waren dat veel engelse woorden raar nederlands uitgesproken werden. Ook werkten mijn animaties niet bij de focus state. Voor de rest had ik vooral nog veel moeite met de screenreader. Ik heb helaas geen tijd gehad voor de A11y test.

4-12-2026
Testen en position dialogs
--

Aantekeningen:

Grid-auto-rows: 5vw; bijvoorbeeld zorgt dat dingen mee schalen met de breedte van het scherm als die veranderd maar niet de hoogte. 5vh schaalt mee met de hoogte en niet de breedte. 5em schaalt met met beide mee.

We hebben met een online test onze html getest en daar kwam uit dat ik spaties had in de namen van mijn afbeeldingen wat niet mocht. Dat heb ik aangepast. Ook heeft Vasilis mij geholpen met het toevoegen van animaties bij het hoveren over de platen. Ze gaan een beetje omhoog en draaien de kant waar het label zit een klein beetje omhoog.

![W3C_test](readme-images/W3C_test.png)

Checkout

- Wat is HTML validatie, waarom is het belangrijk en hoe heb je dat vandaag uitgevoerd? Je kan daaraan zien of de webiste volledig functioneel is en volgens de regels. Het is daarom handig om het optijd te checken zodat niet alles blijft opstapelen.
- Welke dingen vielen je op? Ik mocht geen spaties gebruiken in namen van bestanden.
- Welke feedback heb je ontvangen tijdens het gesprek met je docenten? Feedback van Barbara: maak een doorklikpagina, voeg tekst toe voor meer opvulling, maak je gradient linear ipv radial voor diepte en ga je formulier vormgeven.

Met de deepdive hebben we het gehad over position dialogs waarmee we elementen vrij kunnen verplaatsen over onze website. Dit ging ook erg goed.

![Code_position](readme-images/Code_position_dialog.png)
![Position_dialog](readme-images/Position_dialog.png)

2-12-2026
Beperkingen en responsive grid
--
We hebben uitleg gehad over beperkingen en het gebruik van een screenreader. Dat was best even taai.

![Aantekeingen_beperkingen](readme-images/Aantekeningen_toegankelijkheid.jpg)

Voor de grids heb ik helaas niet veel te laten zien want mn codepens zijn niet opgeslagen, maar het hield in dat we telkens grid layout moesten aapassen aan de wijdte van het scherm. Dat ging me best prima af.

30-11-2026
Formulier
--
We moesten via een website een formulier in onze code zetten. Dit heb ik gedaan en met behulp van Justus heb ik via JavaScript het formulier boven de random website knop gezet.

![Formulier_toevoegen](readme-images/Code_formulier.png)

Ook moesten we meerdere cookie pop-ups analyseren. We kwamen op meerdere conclusies.

- Het vinden van hoelang dingen bewaard blijven was best lastig (bijvoorbeeld bij de volkskrant kon je het pas vinden wanneer je ging kijken bij elke partner apart).
- De partners zijn niet alleen Nederlands maar bijvoorbeeld zelfs Canadees.
- De "makkelijke" route met de gekleurde knop is het voordeligst voor de website en het minst voordelig voor jou. Ze mogen dan heel veel gegevens doorsturen naar partners met advertenties als doeleinde (en dat zijn heel veel partners als je naar de partners lijst kijkt).

Checkout:

- Wat zijn landmark role elements? Dit zijn elementen die de webpagina opdelen. Bijvoorbeeld de footer of een article.
- Wat zijn heading elements en hoe nest je ze? Heading elementen zijn verschillende grootten van kopjes. H1 is de grootste en H6 de kleinste. H1 mag maar 1x voorkomen. De heading elementen lopen steeds af. Dat betekend dat een H3 alleen aanwezig mag zijn op de website als er ook een H2 aanwezig is. Ook mag je geen heading levels overslaan.
- Ik klik op alleen essentiële cookies toestaan (omdat alles afwijzen kan zorgen dat de website niet werkt) als die optie er is. Als die optie er niet is en ik moet handmatig dingen aanpassen sla ik dat over en klik ik gewoon op alles toestaan. Ik wil in 1 click voorbij de cookies pagina komen.

27-11-2026
Evaluatie en feedback
--
We moesten eerst onze zelfevaluatie invullen. Die zet ik hieronder neer als foto:

![Zelfevaluatie](readme-images/Zelfevaluatie_sprint1.jpg)

Daarna had ik het gesprek met Vasilis. Het was een erg positief effect. Ik vertelde dat ik tot mijn verbazing heel goed bij blijf in dit blok (wat vaak mijn zwakke kant is), terwijl de werkdruk veel hoger ligt. Ik was goed opweg en mijn werk zag er goed uit tot nu toe. Het schetsen gaat ook erg goed. De feedback die ik gekregen heb waren meer tips die die handig zijn voor code. Zo kan ik mijn margin in een line doen ipv 4 en is het handiger om in de media query gebruik te maken van max-width (hoeft niet perse, maar werkt vaak beter). Ook het gebruik van rem ipv em werd aangeraden voor het scalen van elementen. Als laatst moest ik nog even de juiste link neerzetten in mujn GitHub repository.

We moesten ook nog een retrospect invullen. Hier zijn mijn bladen:

![Retrospect1](readme-images/Tekening_vogels.jpg)
![Retrospect2](readme-images//Tekening_piek_dal.jpg)
![Retrospect3](readme-images/Tekening_metafoor.jpg)

26-11-2026
Coderen
--
Ik heb vandaag m'n hele homepage gecodeerd. Het enige wat nog mist voor nu is het hover effect omdat ik nog niet perse weet hoe dat ga doen. Ik heb met het coderen op sommige momenten best moeite gehad op eruit te komen. Vooral het over elkaar plaatsen van al mn afbeeldingen was echt een raadsel voor me eerst. Uiteindelijk heb ik het gedaan door alles wat in m'n article stond (de albums, voorkant van de la en de achterkant) op de bodem van het article te zetten (overlappend door position relative). Dan kon ik vanaf daar alles naar boven verplaatsen. Dit werkte super goed. Ik heb heel veel met % gewerkt omdat die goed meewerken als je je website scaled. Ik heb ook een light en dark mode gemaakt, maar eigenlijk vind ik alleen de darkmode versie mooi, omdat die goed het mysterieuze naar voren brengt waar ik voor ging met de donkere sfeer en de lichtgevende elementen. Ook heb ik gezorgd dat bij een weider scherm 2 kolommen ontstaan zodat de tekst links staat en de la rechts (anders werd de la ook te groot). Via een gradient op de achtergrond en een gradient om de tekst heb ik de website een mysterieuze sfeer gegeven wat nieuwschierig maakt.
Ik heb zoveel mogelijk geannoteerd.

![Afbeeldingen_alt_tekst](readme-images/Code_alt_tekst.png)
![Onizchtbare_bullets](readme-images/Code_invisible_bullets.png)
![Code_voor_gradient](readme-images/Code_gradient.png)
![Code_voor_gradient2](readme-images/Code_gradient2.png)
![Tekst_schaduw](readme-images/Code_text_shadow.png)
![Homepage_smal](readme-images/Homepage_smal.png)
![Homepage_wijd](readme-images/Homepage_wijd.png)

25-11-2026
Albums maken en schetsen
--
Ik heb heel eerlijk gezegd niet super goed opgelet in de les. Ik ben namelijk erg bezig geweest met het ontwerpen van alle albums en de la/bak die er omheen zit. Ik heb elk album diepte gegeven (op logische doordacht manier) door ze steeds kleiner te maken en een extra laag toe te voegen per album. Dit was even rekenen omdat ook die 2e laag steeds kleiner moest en ik dit niet wou freestylen maar het met logishe lineaire verkleining. Ook heb ik elk album labels gegeven zodat je de titel weet van het album die je gaat bekijken.

![Albums_met_diepte](readme-images/Albums_met_diepte.png)

Voor de la heb ik een achterkant gemaakt die ook de diepte in gaat en donkerder is van binnen. De voorkant leek eerst op een archief kast maar door een gesprek met Diederik lijkt het nu meer op een flightcase wat veel leuker is omdat het meer met muziek temaken heeft.

![Albums_in_la](readme-images/Album_la.png)

Ook hebben ik en Claudia schetsen gemaakt voor elkaar om contrast te verbeteren.

![Eigen_schets](readme-images/Eigen_schets_contrast.jpg)
![Claudia's_schets](readme-images/Claudias_schets_contrast.jpg)

24-11-2026
Afbeeldingen
--
Ik heb het practicum gelezen en heb aan de hand daarvan even goed nagedacht over het exporteren van mijn afbeeldingen. Omdat ze telkens kleiner worden gaan ze waarschijnlijk stom doen bij het scalen van de website. Vandaar dat ik ze op een frame ga zetten die bij elk album even groot is en onzichtbaar is. Zo scaled alles hetzelfde.

23-11-2026
Bi-weekly geek
--
We hebben het gehad over het internet en daar vrgaen over gesteld. Wij hadden het over de invloed van overheden op het internet. Ook hebben we onderzoeksmethoden gekoppeld aan de vragen van andere groepjes.

![Geek_vragen](readme-images/Geek_1_vragen.jpg)
![Geek_onderzoeksmethoden](readme-images/Geek_1_onderzoeksmethoden.jpeg)

Toen ben ik zelf bezig geweest met het onderzoeken hoe ik mijn albums 3d ging maken en ging scalen zodat het een diepte effect zou krijgen.

![Album_diepte_onderzoek](readme-images/Onderzoek_naar_diepte.png)

Checkout:

- Wanneer wordt een website lelijk? Wanneer er heel veel witruimte ontstaat en regels heel lang worden bij het scalen van de website. Ook als elementen zoals afbeeldingen onproportioneel groot of klein worden.
- Volgende stap om je website responsive te maken? Met het gebruik van grids en @media elementen.
- Kan je het onderbouwen? Denk het wel.

20-11-2026
Feedback en Grid
--
Wat heb ik gedaan?
We begonnen met het vergelijken van onze schetsen. Ik en Mattijs hebben dit bij elkaar gechekt. Ik ben alleen helaas mijn invulveld kwijt... Ik weet gelukkig wel nog wat er ongeveer uit kwam. Mijn la idee was het beste bij veel van de categorieën. Ik moet wel nog even kijken wat ik met light en dark mode ga doen en hoe de la gaat schalen.

Het concert idee deed het ook niet slecht op de test en was wel makkelijker te schalen. Ik twijfelde alleen nogal naar de mogelijkheid ervan. Knoppen op een draaiende wereldbol die meedraaien en dus ook verdwijnen naar de andere kant + bestuurbaar met de slider. Het klonk nogal onrealistisch vonden we.

Het krant idee vonden we zelf een beetje saai en niet heel uitdagend. Deze viel dus al snel af.

Bij het gesprek heb ik de schetsen van de la en de doorklikpagina gepresenteerd. Ze waren hier erg enthousiast over! Vooral het overbrengen van het gevoel van verschillende albums doormiddel van verschil in opmaak vonden ze heel cool. De la zelf was ook erg goed maar ik moet de point of view van de la nog even goed uitdenken (vanaf boven werkt niet en vanaf voor ook niet). De feedback die ik kreeg was dat ik het wel mogelijk voor mezelf moest houden. Ik had veel animaties in mijn hoofd zitten wat wel lastig kan worden. Ik ben wel blij dat dat mijn feedback is, want het laat weten dat ik ambitieus bezig ben en er verder weining op aan te merken is. We hebben als laatst besproken dat ik echt lang niet elk album hoef uit te werken, want dat is veel teveel werk. 1-3 albums is genoeg.

Bij de extra les hebben we grids besproken. Dit was wel een taai onderwerp maar heel erg nuttig. Bij het plaatsen van meerdere elementen op de horizontale as gaat dit me echt heel erg helpen denk ik. We zijn ook bezig geweest met het media element. Voor nu was het om grids aan te passen op basis van schermbreedte. Ook heb ik gevraagd aan Sanne hoe ik tekst kan schalen op basis van de schermgrootte. Dit kon via het Clamp element. Hieronder staan wat screenshots van de oefeningen.

![Grid_oefening](readme-images/Grid_oefening1.png)
![Grid_vis](readme-images/Grid_oefening2.png)
![Grid_kikker_wijd](readme-images/Grid_oefening3.png)
![Grid_kikker_smal](readme-images/Grid_oefening4.png)

19-11-2026
Schetsen en Styleguide
--
Wat heb ik gedaan?
Ik heb 4 schetsen gemaakt aan de hand van 3 ideeën. Mijn ideeën zijn:

- Een la met alle albums. Je kan er dan een album uit halen en dat kom je op een pagina die het gevoel van dat album weergeeft doormiddel van opmaak. Elke doorklikpagina voelt dus helemaal anders.
- De concert scene waar ik bij geweest ben. De wereldbol draait langzaam en op de wereldbol staan de albums. Onderaan de bol staan de oude albums en het spiraalt omhoog naar de nieuwe met Bully bovenaan omdat het de Bully tour is. Je kan zelf de bol ook draaien met een slider.
- Een krant aangezien Ye veel in het nieuws geweest is. Elk element van de krant gaat ergens anders over en leid je naar een pagina over dat onderwerp. Deze vind ik zelf wel het mist sterk.

Bij het maken van de schetsen heb ik voor de la ook een doorklikpagina geschetst, omdat ik de la het leukste idee vind.

![La_idee](readme-images/La_idee_schets.jpg)
![Doorklikpagina_idee](readme-images/Doorklikpagina_idee_schets.jpg)
![Concert_idee](readme-images/Concert_idee_schets.jpg)
![Krant_idee](readme-images/Krant_idee_schets.jpg)

Ik heb ook een soort mini styleguide gemaakt. Ik heb vooral gekeken naar typografie en kleurgebruik voor verschillende albums om dat verschil in gevoel te visualiseren. Hier zijn enkele voorbeelden:

![college_dropout_kleur](readme-images/College_dropout_kleur.png)
![Kids_See_Ghosts_kleur](readme-images/KSG_kleur.png)
![Yeezus_lettertype](readme-images/Yeezus_lettertype.png)
![Ye_lettertype](readme-images/Ye_lettertype.png)

18-11-2026
Visual research en extra les
--
Wat heb ik gedaan?
We hadden eerst de presentatie waarbij we een paar vragen moesten beantwoorden:

- Wat is voor jou de essentie van wat je gepresenteerd heb?
  Kanye West is een van de grootste, invloedrijkste en complexe artiesten ooit. Met de presentatie wou ik een beeld geven over wie hij is.
- Heeft iemand nog een aanvulling?
  Ik had een foutje in mijn presentatie over wanneer Kanye begonnen was maar meer niet.
- Welk gevoel geeft je onderwerp?
  We waren het er met z'n 3en over eens dat het woord stoer het beste paste bij Kanye west (uit de lijst die er was).

Bij visual research zijn we bezig geweest met de template in Miro over het gevoel dat je onderwerp geeft en een crazy 8. Je moest ook een woord geven die het gevoel het beste beschreef. Ik ben voor **Gelaagdheid** gegaan.

Link naar bord: https://miro.com/app/board/uXjVEPsWKDc=/?moveToWidget=3458764690739629018&cot=14

![Gelaagdheid](readme-images/Sfeerwoord.png)

![Crazy_8_visual_research](readme-images/Crazy_8.jpg)

Vragen:

- Wat waren de beste ideeën? Ik vind het terug laten komen van muziek elementen erg belangrijk omdat Kanye West mij vooral muziekaal geraakt heeft (zelf doet ie veel meer dan alleen muziek, denk bijv aan mode). De vinyl en la met platen geven veel gelaagdheid en muziek in een naar voren.
- Zijn uitgangspunten zichtbaar? Ja, er zijn veel laagjes te zien en chaos is terug te zien in de organische boom.
- Is dit online vertaalbaar? Stel ik zou mijn idee met de platen in een la doen kan ik gelaagdheid duidelijk maken via visuele gelaagdheid in de la, maar ook door elke plaat een ander thema en gevoel te geven. Dit geeft gelaagdheid omdat elk hoofdstuk van Kanye dan voelt als een nieuwe aparte laag.
- Is het expressief? Dat denk ik wel. Het lijkt mij heel gaaf om elke periode van Kanye een nieuw gevoel te geven. Dit zorgt wel voor veel uitdaging. Qua animaties heb ik al een idee voor de la. Ik zet de schetsen hieronder.

![Animatie_la_idee](readme-images/La_schetsen.jpg)

Bij de extra les zijn we bezig geweest met kleur, gradients en patronen. We hebben uitleg gekregen over RGB, HSL en HEX. Ik denk dat ik HSL het handigst vind voor het coderen. Ook is met het nut van variabelen nu duidelijk. Gradients vind ik wel erg interessant, omdat ik denk dat ik het wel goed kan gebruiken bij het tonen van het gevoel van een album. Patronen vond ik zelf best lastig en ik weet ook niet of ik er snel wat mee zou doen.

17-11-2026
Inhalen, presentatie en extra les
--
Wat heb ik gedaan?
Ik heb vandaag de stof van de les van maandag gemaakt, want ik was ziek maandag. De stof hielp goed met het begrijpen van wat een digital garden nou inhoud. Een altijd work in progress verzameling van interesses en experimentjes.
![Vergelijken_tuintjes](readme-images/Vergelijken%20digital%20gardens.png)

Ik heb mijn presentatie gemaakt over Kanye West. Ik heb Kanye West als onderwerp voor mijn tuintje gekozen, omdat het mijn eerste stadion concert was en ik sinds dat moment veel meer muziek
ben gaan luisteren. Ook lijkt de vele variatie in wie Kanye is en zijn muziek mij een leuke uitdaging om over te brengen via mijn tuintje.

Bij de extra les zijn we bezig geweest met light en dark mode. Het was uiteindelijk niet heel ingewikkeld, maar toch denk ik dat ik er wel moeite mee had gehad als ik de les niet gevolgd had.

13-11-2026
Schetsen
--
Wat heb ik gedaan?
We kregen schetsles waarbij we bezig waren met lijnen, micro-interacties en nog meer. Het tekenen van micro-interacties was erg leerzaam en het maken van schaduw met een grijze stift heeft een nieuwe wereld voor me geopend.
![tekening_spotify](readme-images/Spotify_schets.jpg)

11-11-2026
Font-face
--
Wat heb ik gedaan?
Ik heb de oefeningen met @font-face die we in de les moesten maken gedaan. Het was eerst even zoeken maar uiteindelijk ging het best makkelijk. Ik heb vooral verschillende tekstopmaak geleerd. Ook het gebruik van id’s kwam bij de laatste erg van pas en die snap ik daardoor nu ook een stuk beter. Ik vind wel alle verschillende displays enzo nogal lastig. Ik weet niet precies wat inline, block, flex, inline-block inhoud. Grid snap ik opzich wel maar die vind ik ook nog lastig.

![Font-face_oefening](readme-images/Typografie_oefening.png)
![neon_en_A2](readme-images/Typografie_oefening2.png)
![code_neon](readme-images/Typografie_code.png)
![code_A2](readme-images/Typografie_code2.png)

10-11-2026
Afmaken werk van gisteren
--
Wat heb ik gedaan?
Ik heb mijn domeinnaam gekocht: Steunteun.nl Ik vond t wel leuk klinken maar ben niet van plan een donatie website te maken ofzo. Ook heb ik VScodium gedownload en helemaal ingesteld. Dat was even puzzelen maar ik ben eruit gekomen. Ook ben ik gelijk bezig geweest met de website oefening. Hierbij leerde ik verschillende mogelijkheden van HTML zoals het maken van een list of het toevoegen van een afbeelding.

9-11-2026
Eerste check-out
--
Wat heb ik gedaan?
Github account aanmaken en mijn website
Ik heb nog geen domeinnaam gekocht want ik wist nog niet waar ik het over ging hebben.
We hebben in ons groepje gekeken naar wat de vorige studenten gemaakt hebben als inspiratie voor wat we zelf willen gaan doen. Daar ben ik helaas nog niet achter gekomen.
