- Voor elke userstory waar aan gewerkt wordt, moet een git branch aangemaakt worden.
- Art taken:
  - Als er art klaar is, dan wordt dit eerst gestuurd in het art-feedback kanaal in, dit wordt dan gecheked door een art lead. 
  - Als dit goed is dan wordt het in Unity gezet door de artist zelf. 
  - Hierna worden potentieel verdere dingen, zoals: implementeren van animaties of toevoegen van effects gedaan door een dev als dit nodig is. 
  - Zodra alle to-do's klaar zijn, wordt er een pull requests aangemaakt. 
  - Deze wordt dan gechecked door een dev of er geen merge issues zijn en of het volgens alle afspraken en conventies is gemaakt. 
  - Als dit goed is, dan wordt de pull request approved en gemerged.
- Dev taken
  - Als er een dev taak klaar is, dan wordt dit eerst getest door een andere dev en als het een belangrijk gameplay element is ook door een artist.
  - Als dit goed is en alle to-do's zijn klaar dan wordt er een pull request gemaakt.
  - Dan word de code en conventies nagekeken door een willekurige dev.
  - Zodra de code goedgekeurd is, dan word het gemerged met de main branch

## Trello Conventions

### User Stories

Aan het begin van het project worden grotendeels van alle userstories gemaakt, maar userstories kunnen altijd later toegevoegd worden aan de "Backlog".

Een user story is een korte beschrijving van wat een speler wil doen in het spel en waarom.

**Formatting:** US.[_Nummer US_] Als [_Persoon_] wil ik dat [_Actie_] omdat [_Doel_].<br>
**Voorbeeld:** US.1 Als speler wil ik dat ik kan slaan zodat ik enemies kan damagen.

Nummer een Userstory altijd na de laatste Bijv: de laatste US is US 20 dan maak jij US 21.

Als een usertstory word aangemaakt dan worden er ook labels aan gegeven, waarvan minimaal dev, art of audio en minimaal een prioriteit.

| Label| Omschrijving |
| ------------- | ------------- |
| HIGHEST PRIORITY | Grote toevoegingen die cruciaal zijn voor het spel, zonder dit deel kan het spel niet of slecht gespeeld worden |
| HIGH PRIORITY | Toevoegingen of verbeteringen die deel zijn van de core gameplay van het spel |
| MEDIUM PRIORITY | Extra's of verbeteringen die niet deel zijn van de core gamepelay |
| LOW PRIORITY | Kleine extra’s of verbeteringen die de gameplay licht verbeteren, maar geen impact hebben op de gameplay of functionaliteit. |
| Art | Taken die gedaan worden door een artist, zoals: models, textures, animaties, etc |
| Dev| Taken die gedaan worden door een developer, zoals: code, implementaties, bug fixes, etc |
| Audio | Het maken, bewerken en opnemen van audio, dit gaat niet over het implementeren |
| User test feedback | Feedback die we gekregen hebben van een user test |

Tijdens de sprint planning plannen we in welke user stories we willen maken die sprint. We kijken eerst naar de hoogste prioriteiten en schatten in hoe lang deze gaat duren door middel van effort points. We schatten ook in hoeveel effort points we hebben in een sprint. Door middel hiervan plannen we in hoeveel user stories we in een sprint kunnen plannen.

Wanneer een Userstory gekozen word door iemand om er aan te werken, dan maakt de gebruiker een To Do list in de Userstory. Wanneer er aan een userstory wordt gewerkt moet deze in de Sprint lijst worden toegevoed. Aan het einde van print worden de openstaande userstories naar de volgende sprint gezet en de afgesloten userstories naar de "US Done 🎉" lijst.

### To-do

Een To-Do is een specifieke taak die moet worden uitgevoerd. Het is vaak kort en actiegericht. To-Do's worden afgeleid van een user story en helpen bij het opdelen van werk in behapbare stukken.

**Formatting:** [_Nummer US_].[_Nummer taak_] [_taak_].<br>
**Voorbeeld:** 1.1 Voeg een slag hitbox aan de player toe.

Nadat je een To-Do aanmaakt moet je deze linken aan de gekoppeld Userstory en in de "To Do" lijst zetten. Wanneer je aan een To-Do gaat werken kan je de To-Do aan jezelf assignen door er over te hoveren en de spatiebalk te clicken. Daarna kan je hem in de "Doing" lijst draggen tot je klaar bent met de To-Do. Wanneer je klaar bent met een To-Do gaat hij in de "In Review" lijst. Wanneer een To-Do op de main branch staat en voldoet aan de Definition of Done kan de To-Do naar "Done 🎉".

### Definition of Done

* De code is geschreven en getest
* Er zijn geen kritieke bugs of crashes
* De feature werkt zoals beschreven in de user story
* De code is gereviewd door een teamlid
* De code is goed gecomment (Naast utility scripts)