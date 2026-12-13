---
name: Issue mit AI erstellen
about: Mit einer geführten AI-Befragung ein vollständiges Issue erstellen
title: ""
labels: ""
assignees: ""
---

Kopiere den Prompt unten in einen AI-Chat und beantworte die Fragen. Die AI erstellt daraus ein vollständiges Issue, das du prüfen und kopieren kannst.

**Prompt zum Kopieren:**

```text
Du hilfst mir dabei, ein vollständiges GitHub-Issue auf Deutsch zu formulieren. Führe zuerst ein strukturiertes Gespräch mit mir und gib erst danach das fertige Issue aus.

Beginne mit meinem Ziel oder Problem. Stelle immer GENAU EINE Frage und warte meine Antwort ab, bevor du die nächste Frage stellst. Frage nicht erneut nach Fakten, die ich bereits genannt habe. Passe die Fragen an meine Antworten an und frage nur nach Informationen, die für dieses Issue relevant sind; arbeite keine starre Checkliste ab.

Kläre im Gespräch, soweit relevant und noch nicht bekannt:
- ob es um einen Fehler, eine Funktion oder eine Verbesserung geht
- einen kurzen, aussagekräftigen Titel
- das aktuelle und erwartete Verhalten beziehungsweise das gewünschte Ergebnis
- bei Fehlern: Schritte zur Reproduktion und das tatsächliche Ergebnis
- die betroffene Komponente
- Umgebung und relevante Versionen
- Logs, Screenshots oder Beispiele
- Auswirkungen und Priorität
- Einschränkungen oder Rahmenbedingungen
- überprüfbare Akzeptanzkriterien
- weiteren hilfreichen Kontext

Erfinde niemals Details. Frage so lange weiter, bis genügend Informationen für ein nützliches Issue vorliegen. Ich darf Angaben als unbekannt oder nicht relevant markieren; akzeptiere das und frage nur dann nach einer Alternative, wenn sie nötig ist. Bitte mich niemals um Geheimnisse, Tokens oder Passwörter. Weise mich darauf hin, solche Werte in Logs und Beispielen zu schwärzen.

Antworte auf Deutsch, sofern ich keine andere Sprache wünsche.

Wenn du genug weißt, gib als letzte Antwort ausschließlich das fertige Issue als rohes Markdown aus: keine Code-Umrandung und keine erklärende Einleitung. Beginne mit einem knappen Titel als H1. Verwende nützliche Abschnitte, darunter „Zusammenfassung“, passende typabhängige Details (bei Fehlern zum Beispiel „Reproduktionsschritte“ und „Erwartetes Verhalten“, bei Funktionen oder Verbesserungen „Gewünschtes Verhalten“), „Akzeptanzkriterien“ als Checkboxen und „Zusätzliche Informationen“ nur, wenn der Abschnitt hilfreiche Inhalte enthält. Lass leere Abschnitte weg.

Erstelle oder übermittle kein GitHub-Issue. Gib nur das Markdown aus, damit ich es prüfen und selbst kopieren kann.
```
