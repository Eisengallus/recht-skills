# Eisengallus in Microsoft Copilot Studio

So richten Sie die acht Skills in einem Agenten in Microsoft Copilot Studio ein. Jeder Skill kommt als
ZIP-Datei mit `SKILL.md`, `references/`, `commands/` und `LICENSE`. Programme müssen Sie dafür weder
installieren noch ausführen.

> **Keine Rechtsberatung.** Die Skills sind Werkzeuge und erbringen keine Rechtsdienstleistung im Sinne des
> Rechtsdienstleistungsgesetzes. Jede Ausgabe ist von einer rechtskundigen Person zu prüfen. Siehe
> [Rechtlicher Rahmen](../README.md#rechtlicher-rahmen).

## Was Sie brauchen

- **Copilot Studio** mit der Möglichkeit, Agenten auf dem **Microsoft Copilot harness** anzulegen. Skills
  lassen sich nur dort hochladen.
- **Copilot Credits.** Die Abrechnung ist verbrauchsabhängig: Auch Bauen, Testen und Auswerten können Credits
  verbrauchen, nicht erst der Betrieb. Klären Sie vorher, wer sie trägt,
  und setzen Sie eine Obergrenze.
- **Die Dateien aus dem [aktuellen Release](https://github.com/Eisengallus/recht-skills/releases/latest):**
  die acht ZIP-Dateien und `agent-anweisung.md`.

| ZIP-Datei | Prüft | Modi |
|---|---|---|
| `recht-grammatik-skill.zip` | Wortlaut | Mehrdeutigkeit, Zeichensetzung, Norm, Umformulieren |
| `recht-logik-skill.zip` | Schlüssigkeit | Prüfen, Klausel, Vergleich, Norm, Korrektur |
| `recht-rhetorik-skill.zip` | Überzeugungskraft | Stresstest, Status, Gliederung, Adressat, Schriftsatz |
| `recht-methodik-skill.zip` | Methode | Auslegung, Analogie, Relation, Stil |
| `recht-beweis-skill.zip` | Beweisführung | Verfahren, Last, Vermutung, Maß, Angebot |
| `recht-anspruch-skill.zip` | Anspruchsaufbau | Schema, Aufbau, Vollständigkeit, Konkurrenz |
| `recht-agb-skill.zip` | AGB-Klauseln | Abgleich, Extraktion, Register |
| `recht-zitat-skill.zip` | Belegform | Prüfen, Liste |

## Modellwahl

Die Skills bestehen aus Text und laufen unter jedem Modell, das Copilot Studio anbietet. Welche Modelle zur
Wahl stehen, legt die Administration Ihres Mandanten fest.

## Einrichten

Copilot Studio zeigt die Oberfläche je nach Spracheinstellung englisch oder deutsch. Die Schritte nennen die
englische Bezeichnung und in Klammern die deutsche; „Skills“ heißen in der deutschen Oberfläche je nach Stand
„Fähigkeiten“ oder „Qualifikationen“.

### 1. Agent anlegen

Legen Sie in [Copilot Studio](https://copilotstudio.microsoft.com) einen neuen Agenten an und wählen Sie den
**Microsoft Copilot harness**, nicht den Standard-Harness. Ein späterer Wechsel ist nicht vorgesehen.

### 2. Anweisung hochladen

Reiter **Build** (Erstellen) → **Instructions** (Anweisungen) → **Upload instructions** →
[`agent-anweisung.md`](agent-anweisung.md).

> **Achtung: Das Hochladen überschreibt die vorhandene Agentenanweisung vollständig.** Eigene Ergänzungen
> gehören in eine eigene Kopie der Datei, die Sie dann hochladen. Was Sie nur im Studio ergänzen, geht beim
> nächsten Hochladen verloren.

Fehlt die Schaltfläche, kopieren Sie den Text der Datei in das Feld **Instructions**.

### 3. Die acht Skills hochladen

Je ZIP-Datei einmal, ohne sie zu entpacken: Reiter **Build** (Erstellen) → **Skills** → **Add skill** →
**Upload a skill**. Prüfen Sie danach, ob alle acht Skills in der Liste stehen.

### 4. Memory ausschalten

Lassen Sie **Memory** ausgeschaltet. Eingeschaltet speichert der Agent je Nutzer Inhalte aus früheren
Gesprächen in einem von Microsoft verwalteten Speicher. Ausschalten löscht Gespeichertes nicht sofort;
gelöscht wird es nach 28 Tagen ohne Nutzung
([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-manage-privacy)).
Jeder Text soll für sich geprüft werden.

### Sonst nichts hinzufügen

Lassen Sie **Knowledge** und **Tools** leer und schalten Sie Websuche und allgemeines Wissen ab, soweit die
Oberfläche das anbietet. Der geprüfte Text kann Sätze enthalten, die sich an den Agenten richten. Jede
zusätzliche Quelle gibt ihm einen Weg, solchen Sätzen zu folgen oder Inhalte nach außen zu geben.

### 5. Veröffentlichen

Testen Sie den Agenten im Bereich **Preview** (Vorschau) und wählen Sie dann oben rechts **Publish**
(Veröffentlichen). Erst damit steht der Agent den Nutzern zur Verfügung.

## Benutzen

Slash-Befehle gibt es in Copilot Studio nicht. Nennen Sie in der Anfrage, was geprüft werden soll, und bei
Bedarf den Modus, etwa „Prüfe die Beweisführung, Modus Last“. Testen Sie zuerst mit einem erfundenen Text.

## Bekannte Grenzen

- **Andere Umgebung:** Copilot Studio setzt eigene Anweisungen vor die Skills und wählt selbst, welcher Skill
  greift. Ergebnisse können deshalb von denen in Claude Code, Cursor oder Codex abweichen.
- **Skill fehlt nach dem Hochladen:** Erscheint ein Skill nicht in der Liste, melden Sie das bitte als
  [Issue](https://github.com/Eisengallus/recht-skills/issues).
- **Lange Anhänge:** Prüfen Sie, ob der Agent einen langen Schriftsatz ganz gelesen hat, etwa mit einer Frage
  nach dem letzten Abschnitt.

## Aktualisieren

Laden Sie die neue ZIP-Datei aus dem Release. Wählen Sie im Reiter **Build** (Erstellen) den Skill aus, dann
**…** → **Replace** (Ersetzen), und wählen Sie die neue Datei. Laden Sie `agent-anweisung.md` nur neu, wenn
sie sich geändert hat, und denken Sie an das Überschreiben.

**Danach erneut veröffentlichen** (**Publish**). Änderungen nach der ersten Veröffentlichung erreichen die
Nutzer erst mit der nächsten Veröffentlichung; bis dahin arbeiten sie mit der vorigen Fassung.

Bewahren Sie die ZIP-Dateien auf: Der Download eines Skills aus Studio ersetzt das vollständige Paket mit
`references/` und `commands/` nicht.

## Lizenz

[MIT](../LICENSE) · © 2026 Eisengallus. Jede ZIP-Datei trägt die Lizenz als `LICENSE`. Zu Namen, Kennzeichen
und Herkunft siehe die [README des Repositoriums](../README.md#lizenz).
