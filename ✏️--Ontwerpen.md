Ik heb er bij het uitvoeren van dit project voor gekozen om geen bijzonder nieuw design te maken, omdat de focus van deze applicatie ligt op het herstructureren van mijn code en het zoeken en filteren van de verschillende vragen (threads) die in `FDND-Stack` de applicatie worden gebruikt. 

Achteraf gezien was dit voor mij ook de juiste beslissing, aangezien ik veel tijd nodig heb gehad om mijn code te herstructureren en werkend te krijgen, veel meer dan ik van tevoren had gedacht. Het zou naar mijn mening dan ook zonde zijn geweest als ik een mooie applicatie had gehad, zonder dat het zoeken en filteren werkte. Ik heb nu een applicatie gemaakt waarbij de technische aspecten werken, maar het design niet op en top is.

## 🤖 Technische schets

<img width="708" alt="Scherm­afbeelding 2023-03-14 om 15 01 19" src="https://user-images.githubusercontent.com/45170095/225025224-093568e4-dc92-4b6a-bec8-e2f78337ebb6.png">

In deze schets is te zien hoe de nieuwe structuur van het filteren in mijn applicatie gaat werken. Helemaal links bij `thread` staat een vraag met alle verschillende opties aangeduid. Helemaal rechts staan alle verschillende `filters` met filter opties aangeduid. Als je als eindgebruiker een thread filtert word deze door alle verschillende filter opties heen gehaald. Tot slot word dan een nieuwe lijst met gefilterde threads gemaakt en deze word opgeslagen in de `filteredThreads` die in het midden te zien is.
