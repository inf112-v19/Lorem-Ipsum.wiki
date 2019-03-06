# Oblogatorisk øvelse 3
### Deloppgave 1: Prosjekt og prosjektstructur 

**1.** Rollene i teamet funker utmerket, vi trenger ikke å oppdaterer hvem som er teamleader eller kundekontakt, og i tillegg trenger vi midlertidig ingen nye roller heller. Teamleader for oss er en som sørger for å følge opp oppgaver og prosjektboard. Kundekontakt for oss er gruppens hovedekspertise på domenet.

**2.** Generelt er vi fornøyd med vår valgte prosjektmetodikk Kanban Project Board, men har erfart at vi kan bli flinkere på å formulere oppgaver. Vi må bli mer spesifikk på hva selve oppgaven innebærer og ikke beskrive oppgaver som “lag den klassen”.

**3.** Vi synes gruppedynamikken er god. Vi samhandler godt og er flinke til å spille på hverandres styrker og å gjøre hverandre gode. 

**4.** Kommunikasjonen i gruppen har fungert greit, men vi kan bli enda flinkere på jevn kommunikasjon via f.eks. Slack for å få raskere respons på Peer review osv.

**5.** Retrospektivt har vi blitt flinkere på å fordele arbeid på møter, jobbe selvstendig og i små grupper. Mellom møtene har vi opprettholdt kommunikasjonen gjennom Slack. Vi har også benyttet oss av ulike branches for segmentere prosjektets features. Dette gjorde parallelt arbeid på ulike deler av prosjektet enklere uten å interferere med hverandres midlertidig arbeid. Ting vi kan forbedre oss på er blant annet å fordele mer konkrete arbeidsoppgaver på møtene, raskere oppfølging på Slack, bli bedre på Peer review, å skrive fler og bedre tester og å skrive mer utfyllende møtereferater. 

**6.** TODO hvorfor har vi forskjellig mengde commits 

**7.** Møtereferat ligger i Github wikien

**8.** 
Vi er enige om at vi må bli bedre på: 
1. Fordele mer konkrete arbeidsoppgaver på møtene. 
2. Bli bedre på Peer review.
3. Skrive fler og bedre tester. 



### Deloppgave 2: krav
**1.** 
* **Krav fra kunden**:
    * Kunne få alle typene bevegelseskort
    * Dele ut 9 kort
    * Velge 5 kort (godkjenne valg/si “nå er jeg klar”)
    * Eksekvere program ut fra valgte kort
    * Besøke flagg
    * Hvis robot går av brettet blir den ødelagt og går tilbake til siste backup
    * Oppdatere backup hvis robot blir stående på skiftenøkkelrute i slutten av en fase
    * Flytte backup ved besøk på flagg
    * Kunne spille en fullverdig runde med alle faser
    * Få nye kort til ny runde
* **De faktiske oppgavene**
    * Bygge brett ut fra en txt fil med en logisk representasjon
    * Implementere logikk for retning basert bevegelse som tar hensyn til spillmekanikken (movePlayer metode)
    * tegne brettet basert på den logiske representasjonen
    * Delt opp spillet i states
    * Kunne få alle typene bevegelseskort 
    * Dele ut 9 kort
    * Velge 5 kort (og i tillegg kunne godkjenne valg)
    * Klart å lage et rammeverk for å senere eksekvere program ut fra valgte kort 
    * Oppdatere backup hvis en robot blir stående på skiftenøkkelrute
    * Flytte backup ved besøk på flagg
    * Hvis en robot går av brettet blir den ødelagt og går tilbake til siste backup
    * Laget rammeverket for at det skal bli lettere å senere implementere nye kort til ny runde
    * kunne spille en runde med faser

**2.** 
* **Teamets prioriterte oppgaver**
    * implementere bevegleseskort og samle disse i en kortstokk
    * implementere mulighet for å dele ut kort til spillere
    * implementere GameObjects
    * implementere Tiles
    * implementere Player
    * bygge et brett fra en txt fil 
    * tegne brettet bygget fra txt filen
    * implementere bevegelses logikk for spillere
    * lage en startscreeen og derfra kunne starte spillet.

**3.** Vi har overordnet fulgt prioriteten til de opprinnelige kravene som de ble gitt, selv om vi ikke fullførte alle kravene.

**4.** Vi verifisere at kravene er oppfylt ved en kombinasjon av manuelle og automatiske tester som bekrefter at koden vår gjør det den skal. I tillegg har vi hatt jevnlige møter for å planlegge og gjennomføre arbeid knyttet opp mot å oppfylle kravene. Akseptansekriteriene for kravene har vi valgt å tolke som “de faktiske oppgavene” som er listet tidligere. Ettersom at disse oppgavene er de opprinnelige kravene brutt ned i kortfattede kriterier mener vi at disse vil være ekvivalent med akseptansekriteriene. 

**5.** Siden forrige iterasjon har vi klart å gjennomføre flesteparten av kravene vi tok utgangspunkt i, men likevel var det enkelte krav vi ikke klare å fullstendig fullføre før innlevering. Vårt valg å gå bort i fra vår opprinnelige implementasjon av brettet fra første iterasjon og heller bygge brettet opp selv fra “bunnen av” medførte at mye av vår tid/arbeid i denne perioden gikk ut på dette. Vi mener dette var et godt valg ettersom at vi nå har en klarere forståelse for hvordan logikken henger sammen med det grafiske som vil gjøre fremtidig arbeid lettere. Dette medførte at vi ikke klarte å fullstendig implementere runde logikken og klarte da ikke å fullføre kravene tilknyttet å spille en fullstendig runde og krav tilknyttet runde logikken. Vi har likevel klart bygge et (etter vår mening) godt rammeverk for videre arbeid med en god plan for hvordan runde logikken skal implementeres fullstendig. 

