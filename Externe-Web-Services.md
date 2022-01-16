### Mögliche Services: 

* Supermarkt APIs: 
  * Rewe
  * Aldi
  * Lidl
  * etc.

* Google Maps API

* [Spoonacular API](https://spoonacular.com/food-api):
  * API mit Informationen zu Zutaten/ Produkten -> Grundlegende Logik funktioniert, einbindung in eigene API hat nicht funktioniert.

* Datenschutz:
  * Keine Probleme, was den Datenschutz angeht, da die APIs jeweils nur zum Abfragen der Produkte und entsprechenden Preise dienen.
  * Bei der Google Maps API sollten keine Probleme entstehen
    * Kostet eventuell Geld? bzw. ab 200€ monatlichen Kosten\

***

###  Proof of Concept:
* Wahrscheinlichstes Anwendungsszenario:
  * Jeder Supermarkt, welche eine Entsprechende API zur freien Nutzung anbietet wird nach Möglichkeit implementiert
  * Will ein Benutzer ein Produkt hinzufügen wird dieses bei den verschiedenen Supermärkten angezeigt und er kann es der Liste hinzufügen 
* Vorteile:
  * Viele Supermärkte bieten eine API, welche kostenlos bzw. einfach zu benutzen ist.
  * Der Benutzer hat immer die Möglichkeit aktuelle Preise zu sehen.
  * Der Benutzer hat eine große Auswahl zwischen verschiedenen Supermärkten. 
* Nachteile:
  * Es kann eventuell länger dauern die einzelnen Datenbanken zu durchsuchen und es muss Arbeit in Abfrageoptimierung gesteckt werden.
    * Lange Wartezeiten wären unangenehm für den Benutzer.      
