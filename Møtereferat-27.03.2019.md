### Deltakere
* Øyvind
* Emily
* Christopher
* Kristoffer
* Henrik

### Resultater siden sist møte
* Spillere får delt ut kort basert på antall helsepoeng. Kort kan også gå i lås.
* Logikken som angår kortlogikk er flyttet fra CardHandGUI til ny klasse: CardManager
* Spiller klassen utvidet. Indeks og isDead metode. 
* Koblet antall spillere og brettype med resten av spillet.

### Diskusjon / problemer / løsninger
* Skriftlige delen av den obligatoriske oppgaven.
  * Ferdigstilles i fellesskap på førstkommende Fredag.
* Diskuterte prosejmetodedikken de foregående ukene.
  * Enighet om at hyppige møter bidrar til raskere progresjon på prosjektet. Gjør det også lettere å få eierskapsforhold til kodebasen.
* Kristoffer fikk tildelt testrolle og ansvar for testreferatet.
  *  Testene skal lages under tett samarbeid med den som har laget koden som testes.
* Løste koblingen mellom valg av antall spillere og brettype ved å endre på en del parametere til konstruktørene til de fleste statene, også lage CardManager i ChooseBoardState.

### Nye oppgaver / plan til neste møte
* Spillere skal kunne sette ut flagg før spillet starter (Henrik)
* Game Over state og pauseknapp med funksjoner (Emily)
* Board skal motta liste med spillere fra menystate (Christopher)
* Fikse bedre testdekning av board(Christopher)
* Grunding testing av CardManager, kortlogikk (Øyvind)
* Implementere alle tile typene (Kristoffer)
* Grundig testing med referat (Kristoffer)