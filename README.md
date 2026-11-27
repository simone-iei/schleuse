# Schleuse

Eine offene Freigabe- und Schutzschicht für persönliche KI-Assistenten.

Status: Konzeptphase. Bewerbung beim Prototype Fund, Jahrgang 03, Förderlinie Innovation (Datensicherheit). Entwicklung geplant ab Juni 2027.

## Problem

Persönliche KI-Assistenten lesen Mails, Kalender und Webseiten und handeln für ihre Nutzerinnen. Versteckte Anweisungen in fremden Inhalten (Prompt Injection) können sie dazu bringen, Daten weiterzuleiten, Termine zu ändern oder Nachrichten zu verschicken. Regeln im Systemprompt sind Bitten an das Modell, keine technische Sperre.

## Ansatz

Schleuse schaltet sich als Gateway für das Model Context Protocol (MCP) zwischen Assistent und Werkzeuge.

1. Herkunftsmarken: Jeder Wert, den ein Werkzeug liefert, wird markiert (eigene Eingabe, eigene Datei, fremde Mail, Webseite).
2. Regeln: Vor jeder Handlung mit Außenwirkung (senden, weiterleiten, posten, löschen, zahlen) prüft Schleuse, ob Empfänger, Ziel oder Inhalt aus fremden Quellen stammen.
3. Freigabe im Messenger: Ist das der Fall, hält Schleuse an und fragt die Nutzerin über Telegram oder Matrix, mit Klartext, woher der Auslöser kam.
4. Regeln in einfacher Sprache: YAML mit deutschsprachigen Vorlagen.
5. Zweites Signal: lokaler Klassifikator für eingehende Texte, gemessen an einem offenen deutsch- und mehrsprachigen Testdatensatz.
6. Prüfprotokoll: hashverkettet, manipulationssicher, als Nachweis menschlicher Aufsicht.

## Architektur

```
Assistent (z. B. Claude Code, offene Agenten)
        |
        v
   Schleuse (MCP-Gateway)
   - Herkunftsmarken
   - Regel-Engine
   - Klassifikator (optional)
   - Protokoll
        |                \
        v                 v
 Werkzeuge (Mail,     Freigabe-Bot
 Kalender, Browser)   (Telegram, Matrix)
```

## Abgrenzung

- LLM Guard, NeMo Guardrails, LlamaFirewall: erkennen Angriffe mit Wahrscheinlichkeiten.
- HumanLayer: Freigaben für Entwicklerteams als Dienst.
- CaMeL (Google DeepMind): Herkunftsverfolgung als Forschungsprototyp.
- Schleuse: alltagstaugliche Verbindung dieser Ideen, ohne Codeänderung am Assistenten, mit Freigabe im Messenger und deutschsprachigen Tests.

## Datensparsamkeit

Schleuse läuft lokal oder auf eigenem Server. Inhalte verlassen das Gerät nicht.

## Lizenz

EUPL 1.2

## Kontakt

Simone Pfliegel
