# Dein erster KI-Skill · Vom Beispiel zur eigenen Regel

**LiftCode · KI-Wissen 02 · Übungsstand 1.1.1**

Eine KI soll aus ein paar Notizen einen Blogeinstieg schreiben und dem Autor eine Frage stellen. Wie bringst du ihr bei, zwischen einem ausgedachten Beispiel und einer eigenen Erfahrung zu unterscheiden?

Mit dem kleinen Redaktionsskill `artikel-einstieg` schreibst du deine erste eigene `SKILL.md`. Du kannst die Datei ohne Anmeldung im Browser erstellen und anschließend mit Codex CLI oder Claude Code ausprobieren.

**[Übung als ZIP herunterladen (v1.1.0)](https://github.com/T010594/liftcode-ki-skill/archive/refs/tags/v1.1.1.zip)** · [Startfassung](start/artikel-einstieg/SKILL.md) · [Vier Prompts](PROMPTS.md) · [Arbeitsblatt](ARBEITSBLATT.md)

## So startest du

Entpacke das ZIP vollständig. Öffne `START.html` lokal im Browser. Du kannst direkt eine Regel ergänzen, den fertigen Text ansehen und die Datei `SKILL.md` herunterladen. Der Editor benötigt keine Verbindung und ruft keine KI auf. Er speichert deine Eingaben erst mit dem Download.

Mit einem Texteditor geht es auch. Kopiere den Ordner `start/artikel-einstieg` in ein neues, leeres Übungsprojekt. Öffne die Kopie der Datei `SKILL.md` als reinen Text. Ergänze deine Regel am Ende und speichere sie als UTF-8. Die Startfassung selbst bleibt erhalten.

## Den Skill verwenden

Für einen KI-Durchlauf brauchst du ein eingerichtetes Werkzeug mit passendem Zugang. Dabei gelten die Bedingungen deines Anbieters. Der folgende Pfad beginnt jeweils im neuen Projektordner. Die Ordner mit einem Punkt sind in vielen Dateimanagern ausgeblendet.

| Werkzeug | Pfad | Aufruf vor dem Auftrag |
| --- | --- | --- |
| [Codex CLI](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/artikel-einstieg/SKILL.md` | `$artikel-einstieg` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/artikel-einstieg/SKILL.md` | `/artikel-einstieg` |

1. Lege nur eine Fassung an den passenden Ort. Kontrolliere die Schreibweise und ob der Browser eine Nummer oder der Editor ein `.txt` angehängt hat.
2. Starte die Anwendung im neuen Projektordner. In Codex CLI kannst du mit `/skills` nach dem Eintrag suchen. Starte die Anwendung bei Bedarf neu.
3. Verwende [die Aufträge](PROMPTS.md) jeweils in einer frischen Sitzung. Nutze erfundene Notizen. Für die Textprobe braucht der Skill weder Skripte noch Zugriff auf andere Dienste.
4. Notiere die **genaue Rückfrage** im [Arbeitsblatt](ARBEITSBLATT.md). Wiederhole den ersten Versuch mit der geänderten Version, dann den zweiten und dritten Auftrag.
5. Vergleiche mit der [Auswertung](loesung/README.md). Für einen Neustart nimm eine frische Kopie aus `start`. Entferne nach der Übung nur deine neu angelegte Skill-Kopie, falls du sie nicht mehr brauchst.

Das Paket enthält eine eigenständige Lernfassung. Die Anleitung folgt dem [Agent-Skills-Format](https://agentskills.io/specification). Stand der Übung ist der 21. Dezember 2026.

## Darf ich das für meine eigenen Projekte verwenden?

Ja, ausdrücklich sogar! Du darfst dieses Übungsprojekt herunterladen, verändern, weitergeben und für deine eigenen privaten oder kommerziellen Projekte verwenden.

Für alle Dateien in diesem Repository gilt die [MIT-Lizenz](LICENSE). Dazu gehören auch der Editor, beide Skill-Vorlagen, die Prompts und das Arbeitsblatt. Wenn du das Projekt oder wesentliche Teile davon übernimmst, behalte den Copyright-Hinweis und den Lizenztext bei. Am einfachsten kopierst du dafür die Datei `LICENSE` mit.

Wenn daraus etwas Spannendes entsteht, freue ich mich, davon zu erfahren!
