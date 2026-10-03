Goblinomics gibt es komplett auf Deutsch. Die Übersetzung pflege ich selbst, und wenn dein Client auf Deutsch läuft, stellt sich das Addon automatisch um. Das Wiki ist auf Englisch, diese Seite gibt dir einen kurzen Überblick und die passenden Links.

### Worum geht's?

Ich wollte ein Addon, das mir drei Dinge sagt: wie viel ich über alle Charaktere hinweg wirklich wert bin, woher mein Gold kommt und wohin es verschwindet, und ob sich eine Farm oder ein Craft lohnt. Goblinomics scannt das Auktionshaus nicht selbst, sondern nimmt die Preise aus TradeSkillMaster oder Auctionator. Alles bleibt in deinen SavedVariables, nichts wird irgendwohin geschickt. Und Gallywix wird neidisch, je reicher du wirst.

### Installation

Am einfachsten über die CurseForge-App. Von Hand: alle Ordner, die mit `Goblinomics` anfangen, nach `World of Warcraft/_retail_/Interface/AddOns/` entpacken und das Spiel komplett neu starten. Ein `/reload` reicht für neue Addon-Ordner nicht. Du brauchst WoW Retail 12.1 und solltest TSM oder Auctionator installiert haben, sonst kennt Goblinomics nur Händlerpreise. Details: [[Installation]].

### Die ersten Schritte

Beim ersten Login fragt dich ein kleines Fenster nach der Preisquelle und den Modulen. Danach öffnest du auf jedem Charakter einmal Bank, Briefkasten und Auktionshaus, damit Goblinomics sieht, was du besitzt. Die Kriegsmeuten-Bank wird dabei gleich mit erfasst. `/gob` öffnet das Hauptfenster, `/gob setup` die Einrichtung. Mehr unter [[Getting started|Getting-started]].

### Die Module

- **Vault** zählt Gold, Auktionen und verkaufbare Items aller Charaktere und der Kriegsmeuten-Bank zu einer Zahl zusammen, der Wealth. Gebundene Items und angelegte Ausrüstung zählen nicht. Items, die sich kaum verkaufen, werden als „spekulativ“ getrennt ausgewiesen. Dazu gibt es das Jealousmeter und Gold-Ziele. → [[Vault and Jealousmeter|Vault-and-Jealousmeter]]
- **Ledger** bucht jede Goldbewegung in eine Kategorie: Auktionshaus, Händler, Reparatur, Quest, Beute, Handwerk, Post oder Sonstiges. Gold, das du an deine eigenen Twinks schickst, zählt nicht als Einnahme. → [[Ledger]]
- **Gatherer** misst Farm-Sessions mit HUD und Gold pro Stunde und meldet wertvolle Beute. → [[Gatherer]]
- **Workshop** weiß, was deine Reagenzien wirklich gekostet haben, rechnet Einfallsreichtum und Konzentration mit ein und zeigt den Profit pro Rezept. Auf der Markt-Liste behältst du die Preise deiner eigenen Produkte im Blick. → [[Workshop]]
- **Dashboard** und **Insights** zeigen alles im Verlauf, mit Geldfluss und Tages- und Wochenreports. → [[Dashboard and Insights|Dashboard-and-Insights]]

Außerdem: den alten Verlauf aus TSM Accounting oder Journalator übernehmen ([[Importing history|Importing-history]]) und mehrere WoW-Accounts zusammenrechnen ([[Linking accounts|Linking-accounts]]).

### Nachschlagen

- [[Settings]]: alle Einstellungen
- [[Commands]]: alle `/gob`-Befehle
- [[FAQ]]: häufige Fragen, zum Beispiel warum deine Wealth von der Zahl in TSM abweicht

### Fehler gefunden?

Melde ihn gern unter https://github.com/xLN1995/goblinomics/issues, auch auf Deutsch. Am meisten hilft mir die Lua-Fehlermeldung (BugSack macht das einfach) und die Ausgabe von `/gob status`. Wie du einen guten Bericht schreibst, steht unter [[Reporting bugs|Reporting-bugs]].

Dir ist in der deutschen Übersetzung etwas Holpriges aufgefallen? Auch das gerne als Issue. Siehe [[Translating]].
