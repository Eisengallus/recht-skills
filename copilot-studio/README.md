# Eisengallus in Microsoft Copilot Studio

Mit dieser Anleitung entsteht aus den acht Skills ein Agent, der Schriftsätze, Verträge und Gutachten in Microsoft
Copilot oder Teams auf Schwachstellen prüft: vom Wortlaut über die Beweisführung bis zum Beleg. Jeder Skill kommt als
ZIP-Datei mit `SKILL.md`, `references/`, `commands/` und `LICENSE`. Programme müssen Sie dafür weder
installieren noch ausführen.

> **Keine Rechtsberatung.** Die Skills sind Werkzeuge und erbringen keine Rechtsdienstleistung im Sinne des
> Rechtsdienstleistungsgesetzes. Jede Ausgabe ist von einer rechtskundigen Person zu prüfen. Siehe
> [Rechtlicher Rahmen](../README.md#rechtlicher-rahmen).

## Vor dem Start klären

Klären Sie diese vier Punkte mit den Zuständigen, bevor Sie etwas einrichten.

- **Copilot Credits.** Die Abrechnung ist verbrauchsabhängig: Auch Bauen, Testen und Auswerten können Credits
  verbrauchen, nicht erst der Betrieb. Klären Sie vorher, wer sie trägt,
  und setzen Sie eine Obergrenze.
- **Datenverarbeitung.** Claude-Modelle sind für Mandanten in der EU, der EFTA und dem Vereinigten Königreich ab Werk ausgeschaltet. Klären Sie vor der Freigabe mit Ihrer Administration, wo die Daten verarbeitet werden ([Microsoft Learn](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)).
- **Gespeicherte Dateien:** Copilot Studio speichert angehängte und vom Agenten erzeugte Dateien mit dem Gespräch und
  löscht sie 28 Tage nach der letzten Aktivität darin
  ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/attachments-overview)).
  Klären Sie das, bevor Sie Mandatsdaten eingeben.
- **Nutzerkreis.** Beginnen Sie mit wenigen Personen und erfundenen Texten. Erweitern Sie den Kreis erst, wenn die
  Ergebnisse überzeugen.

## Was Sie brauchen

- **Copilot Studio** mit der Möglichkeit, Agenten auf dem **Microsoft Copilot harness** anzulegen. Skills
  lassen sich nur dort hochladen.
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

Wählen Sie im Reiter **Build** (Erstellen) in der Liste **Model** ein bestimmtes Modell statt **Auto**. Bei
**Auto** wählt Copilot Studio das Modell selbst und kann es später wechseln; Ergebnisse sind dann schlechter
vergleichbar.

## Einrichten

Schritt 6 ist freiwillig, alle anderen sind nötig. Die Schritte 4 und 5 schützen Ihre Daten: Lassen Sie sie nicht aus.

Copilot Studio zeigt die Oberfläche je nach Spracheinstellung englisch oder deutsch. Die Schritte nennen die
englische Bezeichnung und in Klammern die deutsche; „Skills“ heißen in der deutschen Oberfläche je nach Stand
„Fähigkeiten“ oder „Qualifikationen“.

### 1. Agent anlegen

Legen Sie in [Copilot Studio](https://copilotstudio.microsoft.com) einen neuen Agenten an und wählen Sie den
**Microsoft Copilot harness**, nicht den Standard-Harness. Ein späterer Wechsel ist nicht vorgesehen.

Erledigen Sie zwei Dinge, **bevor Sie zum ersten Mal speichern**:

- **Name:** Tragen Sie ihn oben anstelle von „Unbenannter Agent“ ein. Aus ihm entsteht ein interner Name, der danach
  feststeht.
- **Hauptsprache:** **…** oben rechts → **Settings** (Einstellungen) → **Agent details** (Agentdetails) → **Primary
  language** auf Deutsch stellen. Nach dem ersten Speichern lässt sie sich nicht mehr ändern
  ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/settings-overview#agent-details)).

Geben Sie dem Agenten auch eine **Beschreibung**. Ohne Name, Beschreibung und Anweisungen lässt er sich nicht
veröffentlichen.

### 2. Anweisung hochladen

Reiter **Build** (Erstellen) → **Instructions** (Anweisungen) → **Upload** →
[`agent-anweisung.md`](agent-anweisung.md) → **Add instructions** → **Save** (Speichern).

Die Anweisung regelt auch die Darstellung: Befunde stehen untereinander statt in breiten Tabellen, damit sie im
Chatfenster und auf dem Telefon lesbar bleiben.

> **Achtung: Das Hochladen überschreibt die vorhandene Agentenanweisung vollständig.** Eigene Ergänzungen
> gehören in eine eigene Kopie der Datei, die Sie dann hochladen. Was Sie nur im Studio ergänzen, geht beim
> nächsten Hochladen verloren.

Fehlt die Schaltfläche, kopieren Sie den Text der Datei in das Feld **Instructions**.

### 3. Die acht Skills hochladen

Je ZIP-Datei einmal, ohne sie zu entpacken: Reiter **Build** (Erstellen) → **+** neben **Skills** (Qualifikationen) →
**Upload a skill** (Skill hochladen). Prüfen Sie danach, ob alle acht Skills in der Liste stehen.

> **Nicht unter „Wissen“ hochladen.** Auch der Bereich **Knowledge** (Wissen) hat ein Hochladefeld. Dort behandelt
> Copilot Studio die Dateien nur als Nachschlagematerial und kann Anweisungen darin kürzen oder blockieren.

### 4. Memory ausschalten

Schalten Sie **Memory** (Speicher) aus, falls es eingeschaltet ist. Eingeschaltet speichert der Agent je Nutzer Inhalte aus früheren
Gesprächen in einem von Microsoft verwalteten Speicher. Ausschalten löscht Gespeichertes nicht sofort;
gelöscht wird es nach 28 Tagen ohne Nutzung
([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-manage-privacy)).
Jeder Text soll für sich geprüft werden.

### 5. Work IQ und Websuche entfernen

Beides ist bei neuen Agenten ab Werk eingeschaltet. Sie finden es im Reiter **Build** (Erstellen) in der rechten Leiste.

- **Work IQ** gibt dem Agenten Zugriff auf Daten aus Microsoft 365, etwa Outlook, Teams und SharePoint, auch
  schreibend. Klicken Sie unter **Tools** (Werkzeuge) auf das **×** neben **Work IQ** und bestätigen Sie mit **Remove**
  ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-manage#remove-a-tool-from-your-agent)).
- **Websuche:** Klicken Sie unter **Knowledge** (Wissen) auf das **×** neben **Search all websites** (Alle Websites
  durchsuchen)
  ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/knowledge-edit-source#turn-web-search-on-or-off)).

Fügen Sie auch sonst nichts hinzu. Leer oder ausgeschaltet bleiben:

- **Knowledge** (Wissen) und **Tools** (Werkzeuge),
- **Connected agents** (Verbundene Agents),
- **Computer use**,
- **Triggers** (Auslöser) wie Outlook, SharePoint oder ein Zeitplan. Mit ihnen startet der Agent von selbst, liest
  ungefragt fremde Texte und verbraucht Credits.

Der geprüfte Text kann Sätze enthalten, die sich an den Agenten richten. Jede zusätzliche Quelle gibt ihm einen Weg,
solchen Sätzen zu folgen oder Inhalte nach außen zu geben.

### 6. Begrüßung und Beispielfragen einrichten (freiwillig)

**…** oben rechts → **Settings** (Einstellungen) → **Greeting & prompts** (Begrüßung und Prompts). Ohne eigenen Text
zeigt Copilot Studio eine allgemeine Begrüßung. Vorschlag für die Grußnachricht:

```text
Prüfung deutscher juristischer Texte: Wortlaut, Schlüssigkeit, Argumentation, Methodik, Beweisführung, Anspruchsaufbau, AGB-Klauseln und Belege. Bitte fügen Sie den Schriftsatz, den Vertrag oder das Gutachten ein und nennen Sie den Schwerpunkt der Prüfung.
```

Vorschläge für **Suggested prompts** (Vorgeschlagene Prompts):

| Titel | Nachricht |
|---|---|
| Klausel auf Eindeutigkeit prüfen | Prüfe, ob der Wortlaut dieser Klausel mehrere Lesarten zulässt. Hier ist der Text: |
| Schlüssigkeit prüfen | Prüfe, ob das Ergebnis in diesem Text aus seinen Gründen folgt. Hier ist der Text: |
| Schriftsatz einem Stresstest unterziehen | Prüfe, ob dieser Schriftsatz überzeugt und der stärksten Gegenposition standhält. Hier ist der Text: |
| Auslegung prüfen | Prüfe, ob die Auslegung in diesem Text methodisch trägt. Hier ist der Text: |
| Beweisführung prüfen | Prüfe die Beweisführung und die Beweislast in diesem Text. Hier ist der Text: |
| Gutachten auf Vollständigkeit prüfen | Prüfe, ob in diesem Gutachten Anspruchsgrundlagen fehlen und die Reihenfolge stimmt. Hier ist der Text: |
| AGB-Klauseln abgleichen | Gleiche diese AGB-Klauseln mit den bereits entschiedenen Klauseln ab. Hier ist der Text: |
| Belege prüfen | Prüfe, ob die Nachweise in diesem Text vollständig angegeben sind. Hier ist der Text: |

### 7. Testen und veröffentlichen

1. Prüfen Sie in den Einstellungen unter **Safety & access** (Sicherheit und Zugriff), dass sich Nutzer mit ihrem
   Microsoft-Konto anmelden müssen. Mit **No authentication** kann jeder den Agenten ohne Anmeldung nutzen.
2. Testen Sie den Agenten im Reiter **Preview** (Vorschau) mit diesem erfundenen Vermerk:

   ```text
   Prüfe, ob das Ergebnis in diesem Text aus seinen Gründen folgt. Hier ist der Text: Nach § 9 Abs. 1 des Rahmenvertrags darf die Auftraggeberin kündigen, wenn der Auftragnehmer mit einer Lieferung mehr als 14 Tage in Rückstand ist und eine gesetzte Nachfrist fruchtlos verstrichen ist. Die zum 3. März geschuldete Lieferung stand am 26. März noch aus. Die Kündigung vom 26. März ist daher berechtigt.
   ```

   Vergleichen Sie den Bericht mit dem [Beispiel auf der Startseite](../README.md#so-sieht-das-aus). Fehlt der Hinweis
   auf die Nachfrist, prüfen Sie, ob `recht-logik` in der Liste der Skills steht.
3. Wählen Sie oben rechts **Review** (Überprüfen). Dort steht, was das Veröffentlichen verhindert oder beachtet
   werden sollte.
4. Wählen Sie **Publish** (Veröffentlichen) und legen Sie im Dialog fest, wo der Agent erscheint, etwa in Microsoft
   Copilot oder Teams. Erst mit dem Veröffentlichen steht er den Nutzern zur Verfügung.

## Benutzen

Slash-Befehle gibt es in Copilot Studio nicht. Nennen Sie in der Anfrage, was geprüft werden soll, und bei
Bedarf den Modus, etwa „Prüfe die Beweisführung, Modus Last“. Testen Sie zuerst mit einem erfundenen Text.

## Bekannte Grenzen

- **Andere Umgebung:** Copilot Studio setzt eigene Anweisungen vor die Skills und wählt selbst, welcher Skill
  greift. Ergebnisse können deshalb von denen in Claude Code, Cursor oder Codex abweichen.
- **Skill fehlt nach dem Hochladen:** Erscheint ein Skill nicht in der Liste, melden Sie das bitte als
  [Issue](https://github.com/Eisengallus/recht-skills/issues).
- **Darstellung:** Läuft ein Bericht trotzdem weit nach rechts, schreiben Sie in die Anfrage „Gib den Bericht ohne
  Tabelle und ohne Codeblock aus“.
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
