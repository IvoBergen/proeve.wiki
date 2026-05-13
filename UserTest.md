# Inleiding:

In dit document wordt de feedback uit verschillende tests en evaluaties verzameld en geanalyseerd. 
Het doel hiervan is om inzicht te krijgen in de gebruikerservaring en mogelijke verbeterpunten binnen het systeem.

Op basis van deze feedback zijn concrete verbeteringen geformuleerd in de vorm van user stories. 
Deze user stories helpen bij het gestructureerd doorontwikkelen van het project in volgende iteraties.

### Iteratie 1 – Playtests

**Datum:** 20-03-2026  


https://github.com/user-attachments/assets/5fc4aa4b-ac50-46ba-b83b-0c03bfe68745

https://github.com/user-attachments/assets/69014b28-2826-440d-81fb-d6f9027a1785




## User Test: Chanti Linscheer

### Player Movement
- **Vind je de besturing duidelijk?**  
  Ja, alleen spatie voor interacties is een beetje onduidelijk.

- **Hoe voelt de movement?**  
  Beetje glitchy.

- **Wat vind je van de player camera?**  
  Glitchy.

- **Wat zou je willen aanpassen?**  
  Player camera verbeteren.

### Dialog System
- **Wat vind je van de positie van de dialog?**  
  Beetje hoog, maar prima.

- **Vind je het activeren van de dialog duidelijk?**  
  Ja.

- **Vind je de knoppen om het te activeren fijn?**  
  Ja.

- **Wat zou je willen aanpassen?**  
  Geen specifieke opmerkingen.

## User Test: Calvin SB2B


https://github.com/user-attachments/assets/0119d1f6-0c9c-455b-83f4-6726980e6e60



### Player Movement
- **Vind je de besturing duidelijk?**  
  Ja.

- **Hoe voelt de movement?**  
  Basic.

- **Wat vind je van de player camera?**  
  Prima, maar Y-rotatie mag sneller.

- **Wat zou je willen aanpassen?**  
  Mogelijkheid om te rennen.

### Dialog System
- **Wat vind je van de positie van de dialog?**  
  Mag kleiner.

- **Vind je het activeren van de dialog duidelijk?**  
  Ja hoor.

- **Vind je de knoppen om het te activeren fijn?**  
  Oké.

- **Wat zou je willen aanpassen?**  
  UI mag kleiner.

### Interaction System
- **Vind je het activeren van de dialog duidelijk?**  
  Ja.

- **Vind je de knoppen om het te activeren fijn?**  
  Ja.

- **Wat zou je willen aanpassen?**  
  Klein geluidje bij het indrukken van **E**.

##  User Stories (na playtests)

###  Movement Systeem

- **User Story:**  
  Als speler wil ik dat de beweging vloeiend en responsief aanvoelt, zodat ik geen glitchy ervaring heb.  
  **Prioriteit:** Hoog

- **User Story:**  
  Als speler wil ik kunnen rennen, zodat ik sneller kan navigeren in de gamewereld.  
  **Prioriteit:** laag

- **User Story:**  
  Als speler wil ik dat de camera Y-rotatie sneller reageert, zodat ik makkelijk kan rondkijken.  
  **Prioriteit:** Midden


### UI & Dialog

- **User Story:**  
  Als speler wil ik dat de dialog UI kleiner en logisch gepositioneerd is, zodat het niet te veel schermruimte inneemt.  
  **Prioriteit:**  Laag-Midden

- **User Story:**  
  Als speler wil ik duidelijk zien hoe ik dialog activeer, zodat er geen verwarring ontstaat bij interacties.  
  **Prioriteit:** Hoog
---

# Iteratie 2 – Playtests (27-03-2026)

## User Test: Alyssar

### Player Movement
- **Wat vind je van de movement?**  
  Goed.

- **Wat vind je van de camera movement?**  
  Beetje sloom, sensitivity aanpassen zou helpen.

- **Wat zou je willen veranderen?**  
  Alleen de camera (sneller / gevoeliger maken).

### Dialog System
- **Wat vind je van het dialog systeem?**  
  Wel goed.

- **Wat vind je van de UI positie?**  
  Goed.

- **Wat zou je willen veranderen?**  
  Niks.


### Timer
- **Wat vind je van de UI positie?**  
  Goed.

- **Wat zou je willen veranderen?**  
  Niks.



### Input System
- **Is het duidelijk aangegeven?**  
  Ja.

- **Wat vind je van de input controls?**  
  Goed.

- **Wat zou je willen veranderen?**  
  Niks.



## User Test: Otis van Amstel

### Player Movement
- **Wat vind je van de movement?**  
  Goed, maar camera was shaky (mogelijk door hardware).

- **Wat vind je van de camera movement?**  
  Shaky.

- **Wat zou je willen veranderen?**  
  Minder shakiness.



### Dialog System
- **Wat vind je van het dialog systeem?**  
  Goed, maar navigatie kan beter (bijv. met toetsen zoals A/D).

- **Wat vind je van de UI positie?**  
  Kan duidelijker, bijv. tekst van chef tussen haakjes en dubbele punt.

- **Wat zou je willen veranderen?**  
  Betere navigatie + duidelijkere tekst.  
  Misschien dat het text-effect duidelijker maakt dat letters één voor één verschijnen.

### Timer
- **Wat vind je van de UI positie?**  
  Goed.

- **Wat zou je willen veranderen?**  
  Voelt nog “beta”.


### Input System
- **Is het duidelijk aangegeven?**  
  Nog niet.

- **Wat vind je van de input controls?**  
  Normaal.

- **Wat zou je willen veranderen?**  
  Duidelijkere uitleg van inputs.  
  Misschien een pop-up in beeld.

## User Stories (na iteratie 2)

### Camera

- **User Story:**  
  Als speler wil ik de camera sensitivity kunnen aanpassen, zodat de camera niet te sloom aanvoelt.  
  **Prioriteit:** Midden

- **User Story:**  
  Als speler wil ik een stabiele camera zonder shakiness, zodat de game comfortabel speelbaar is.  
  **Prioriteit:** Hoog

### Input System

- **User Story:**  
  Als speler wil ik dat controls duidelijk zichtbaar zijn, zodat ik meteen weet wat ik moet doen.  
  **Prioriteit:** Hoog


### Dialog System

- **User Story:**  
  Als speler wil ik door dialog opties kunnen navigeren met toetsen (bijv. A/D of pijltjes), zodat het sneller en intuïtiever werkt.  
  **Prioriteit:** Midden

- **User Story:**  
  Als speler wil ik dat dialog tekst duidelijk onderscheid maakt tussen sprekers, zodat ik beter begrijp wie wat zegt.  
  **Prioriteit:** Midden


### UI / Feedback

- **User Story:**  
  Als speler wil ik dat de UI er afgewerkt uitziet, zodat de game niet “beta” aanvoelt.  
  **Prioriteit:** Midden

# Iteratie 3 – Playtests

**Datum:** 06-05-2026  


## userTest: Nadine Couvée

Eerste indruk
•	Wat was je eerste indruk van het spel? 
Opvallende textures, kleuren passen goed bij elkaar en de controls zijn makkelijk te begrijpen.
•	Wat dacht je dat je moest doen toen je begon? 
Met de NPCS praten en die gaven mij een quest dus dat was duidelijk.

________________________________________
 Controls & Tutorial
•	Waren de controls duidelijk uitgelegd? 
Ja. WASD universeel voor lopen. Ik had wel de neiging om shift in te drukken voor rennen maar die feature zat er helemaal niet in.
•	Wat was onduidelijk of ontbrak? 
Wat er op clipboard stond, wat je moest doen op het clipboard en waar de timer voor was.

•	Hoe zou je de uitleg verbeteren? 
Betere font en grammatica. Misschien een checklist als je iets af hebt gemaakt in de quest?
________________________________________
 Main Menu
•	Vind je het main menu overzichtelijk? 
De Font. De title van de game mag duidelijker.
•	Kon je snel vinden wat je zocht? 
Ja. Er mocht wel een indicator komen boven de NPC.

________________________________________
 Doel van het spel
•	Was het duidelijk wat je doel is? 
Ja. Elke keer een Andere quest afmaken maar de vijandschepen dat snapte ik niet.
•	Zo nee: wat miste er? 
Verhaallijn voor de vijandschepen?

•	Wanneer werd het voor jou wél duidelijk (indien van toepassing)? \
nooit

________________________________________
Clipboard
•	Vond je het goed dat de aanwijzingen werden opgeslagen op het klembord? 
Ja. Maar mag duidelijker aangetoond worde met een goede font.
•	Was het duidelijk dat je de pagina kon omslaan naar het gok-systeem? 
Nee ik vond het niet duidelijk

________________________________________
 Guess System
•	Begrijp je hoe het guess system werkt? 
Nee
•	Zou je een extra bevestiging willen?
(bijv. “Weet je zeker dat je dit schip wilt raden?”) 
Weer een pijltje of iets die je keuze highlight.

•	Wat vond je moeilijk of verwarrend? 
De quests.
•	Wat vond je leuk eraan? 
Leuke minigames

•	Wat zou je veranderen? 
De moeilijkheidsgraad van sommige minigames anders doe je te lang over binnen de tijd.

________________________________________
Pause Menu
•	Was het pause menu logisch en makkelijk te gebruiken? 
Ja? Niet gebruikt volgens mij
•	Mis je opties?
(bijv. settings, sensitivity, etc.) 
Muziek setting.
________________________________________
 Audio
•	Welke rol zou audio volgens jou moeten spelen in dit spel? 
Meer achtergrond muziek.

•	Zou je liever: 
o	subtiele achtergrondmuziek 
o	spannende muziek 
o	of minimale audio
hebben? 

Subtiele achtergrond muziek.

•	Wat voor soort sound effects zouden volgens jou goed passen? 
Loop sound effects.
________________________________________
 Algemene ervaring
•	Wat vond je het leukste onderdeel? 
De charaters 
•	Wat vond je het minst leuk? 
de onduidelijkheid van het guess system
•	Zou je dit spel spelen als het af is? Waarom wel/niet? 
Misschien, ben niet zo fan van de marine.
________________________________________
 Art
•	De dingen die een kleur hebben (textures): lijkt het op PS1-stijl? 
ik vind de kleuren leuk 
•	Voelt het als de binnenkant van een schip? 
ja 
•	Voelt de scaling goed? 
ja prima
•	Wat vind je van het kleurenpalet? 
Ik vind de charaters heel leuk
________________________________________
Mini-games
•	Wat vond je van de chef minigame? 
ik vond het in het begin onduidelijk maar na het lezen van de uitleg vond ik het wel duidelijk
•	Wat vond je van de draadjes puzzel? 
ik vond hem moeilijk ook omdat ik weining tijd had
•	Wat vond je van de sticky note minigame? 
wel leuk
•	Wat vond je van de keycard game? 
ik vond het een beetje onduidelijk hoe ik hem open maak
________________________________________
 Algemene verbeterpunten
•	Zijn er nog algemene verbeterpunten of dingen die je anders zou willen zien in het spel?
duidelijker raad pagina 

## UserTest Calvin Kop

 Eerste indruk
•	Wat was je eerste indruk van het spel? 
Beter toen ik het eerst speelde er was meer de een block
•	Wat dacht je dat je moest doen toen je begon? 
Van hoe ik eruit kon gaan dus de kamer


________________________________________
 Controls & Tutorial
•	Waren de controls duidelijk uitgelegd? 
Ja het waren de basic controlls
•	Wat was onduidelijk of ontbrak? 
De gambeling was een beetje onduidelijk
•	Hoe zou je de uitleg verbeteren? 
Niet fake gambeling erin zetten

________________________________________
 Main Menu
•	Vind je het main menu overzichtelijk? 
Ja 
•	Kon je snel vinden wat je zocht? 
ja

________________________________________
 Doel van het spel
•	Was het duidelijk wat je doel is? 
Niet echt want ik moest blijkbaar papieren vinden kwam ik pas bij het eind mee achter

•	Zo nee: wat miste er? 
Er boven

•	Wanneer werd het voor jou wél duidelijk (indien van toepassing)? 
Toen ik pas bij het eind was
________________________________________
Clipboard
•	Vond je het goed dat de aanwijzingen werden opgeslagen op het klembord? 
Ik keek er niet naar
•	Was het duidelijk dat je de pagina kon omslaan naar het gok-systeem? 
Controls niet maar dat dat het like geen gok ding was was wel jammer

________________________________________
 Guess System
•	Begrijp je hoe het guess system werkt? 
nee
•	Zou je een extra bevestiging willen?
(bijv. “Weet je zeker dat je dit schip wilt raden?”) 
ja
•	Wat vond je moeilijk of verwarrend? 
Eigelijk in me playtest wis tik niet da tik moest guesen

•	Wat vond je leuk eraan? 
Niet veel

•	Wat zou je veranderen? 
Het iets duidelijker maken dus dat de controllers duidelijk zijn van die TAB ding en er uitleg mee geven
________________________________________
 Pause Menu
•	Was het pause menu logisch en makkelijk te gebruiken? 
ja
•	Mis je opties?
(bijv. settings, sensitivity, etc.) 
•	graphics


________________________________________
 Audio
•	Welke rol zou audio volgens jou moeten spelen in dit spel? 
Ik hoorde bijna geen geluid
•	Zou je liever: 
o	subtiele achtergrondmuziek 
o	spannende muziek () + dit
o	of minimale audio
hebben? 

•	Wat voor soort sound effects zouden volgens jou goed passen? 
buttons

________________________________________
 Algemene ervaring
•	Wat vond je het leukste onderdeel? 
Mini games

•	Wat vond je het minst leuk? 
De gokken

•	Zou je dit spel spelen als het af is? Waarom wel/niet? 
Dat wee tik nog niet nu valt er nog niet echt veel te beleven 
________________________________________
 Art
•	De dingen die een kleur hebben (textures): lijkt het op PS1-stijl? 
beetje
•	Voelt het als de binnenkant van een schip? 
Alles behalve
•	Voelt de scaling goed? 
Nog niet
•	Wat vind je van het kleurenpalet? 
Ja prima

________________________________________
 Mini-games
•	Wat vond je van de chef minigame? 
Ja prima was niet eerst wat ik moest doen ff
•	Wat vond je van de draadjes puzzel? 
Among us

•	Wat vond je van de sticky note minigame? 
Niet gedaan
•	Wat vond je van de keycard game? 
Ik wist niet dat een game was

________________________________________
 Algemene verbeterpunten
•	Zijn er nog algemene verbeterpunten of dingen die je anders zou willen zien in het spel?
Meer story en gameplay

### User Stories na deze iteratie
Clipboard Uitleg
Als speler wil ik duidelijke uitleg over het clipboard, zodat ik begrijp waar clues en objectives staan.

Guess Page Navigatie
Als speler wil ik duidelijk zien dat ik pagina’s kan omslaan in het clipboard, zodat ik het guess system kan vinden.

Guess Selection Highlight
Als speler wil ik een highlight of pijltje zien op mijn keuze in het guess system, zodat ik weet welk schip geselecteerd is.

Guess Confirmation
Als speler wil ik een bevestigingsscherm krijgen voordat ik een schip raad, zodat ik geen verkeerde keuze maak per ongeluk.

Duidelijker Doel
Als speler wil ik vanaf het begin weten wat mijn hoofddoel is, zodat ik begrijp waarom ik clues verzamel.

Mini-game Balancing
Als speler wil ik dat moeilijke mini-games beter gebalanceerd zijn qua tijdslimiet, zodat ze eerlijker aanvoelen.

Achtergrondmuziek
Als speler wil ik subtiele achtergrondmuziek horen, zodat het schip minder stil aanvoelt.

Sound Effects
Als speler wil ik sound effects horen bij lopen, knoppen en interacties, zodat acties meer feedback geven.

Betere Font
Als speler wil ik een duidelijkere font zien in UI en menu’s, zodat tekst beter leesbaar is.


