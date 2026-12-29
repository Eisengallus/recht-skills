<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-dunkel.png">
  <img src="assets/readme-hell.png" alt="„Die Kündigung vom 26. März ist daher berechtigt.“ Markiert ist das Wort daher, dazu die Notiz: Der Schluss trägt nicht. Der Vertrag verlangt eine Nachfrist. Belegt ist keine." width="100%">
</picture>

# Eisengallus · Prüfwerkzeuge für juristische Texte

**Finden Sie die Schwachstelle in Ihrem Schriftsatz, bevor die Gegenseite sie findet.** Acht Skills für Claude Code,
Cursor, Codex und Microsoft Copilot Studio prüfen, ob ein juristischer Text nach deutschem Recht trägt: vom Wortlaut
über die Beweisführung bis zum Beleg.

[Beispiel](#so-sieht-das-aus) · [Die acht Skills](#welcher-skill-passt) · [Installation](#installation) ·
[Copilot Studio](copilot-studio/) · [Vertraulichkeit](#vertraulichkeit) · [Grenzen](#rechtlicher-rahmen)

> **Keine Rechtsberatung.** Die Skills sind Werkzeuge und erbringen keine Rechtsdienstleistung im Sinne des
> Rechtsdienstleistungsgesetzes. Jede Ausgabe ist von einer rechtskundigen Person zu prüfen.

## So sieht das aus

Ein erfundener Vermerk, geprüft mit `/recht-logik:pruefen`:

> „Nach § 9 Abs. 1 des Rahmenvertrags darf die Auftraggeberin kündigen, wenn der Auftragnehmer mit einer Lieferung
> mehr als 14 Tage in Rückstand ist und eine gesetzte Nachfrist fruchtlos verstrichen ist. Die zum 3. März
> geschuldete Lieferung stand am 26. März noch aus. Die Kündigung vom 26. März ist daher berechtigt.“

Das liest sich schlüssig, ist es aber nicht. Der Befund, hier verkürzt:

| Stelle | Was fehlt | Behebung |
|---|---|---|
| Satz 3: „… ▸daher berechtigt◂ …“ | Der Vertrag verlangt Rückstand **und** Nachfrist. Belegt ist nur der Rückstand. | Nachfrist belegen |

Der Bericht hält auch fest, was trägt, hier der Rückstand von mehr als 14 Tagen, und was sich nicht prüfen ließ.
Findet der Skill nichts, sagt er das ausdrücklich.

## Welcher Skill passt?

| Ihre Frage | Skill | Zum Ausprobieren |
|---|---|---|
| Lässt sich dieser Satz auch anders lesen? | [`recht-grammatik`](recht-grammatik/) | `/recht-grammatik:mehrdeutigkeit` |
| Folgt mein Ergebnis wirklich aus den Gründen? | [`recht-logik`](recht-logik/) | `/recht-logik:pruefen` |
| Wo wird die Gegenseite angreifen? | [`recht-rhetorik`](recht-rhetorik/) | `/recht-rhetorik:stresstest` |
| Trägt meine Auslegung oder Analogie? | [`recht-methodik`](recht-methodik/) | `/recht-methodik:auslegung` |
| Wer muss was beweisen, und reicht mein Beweisangebot? | [`recht-beweis`](recht-beweis/) | `/recht-beweis:last` |
| Habe ich eine Anspruchsgrundlage übersehen? | [`recht-anspruch`](recht-anspruch/) | `/recht-anspruch:vollstaendigkeit` |
| Steht eine solche Klausel im mitgelieferten Register entschiedener Klauseln? | [`recht-agb`](recht-agb/) | `/recht-agb:abgleich` |
| Reichen meine Angaben, um jede Fundstelle zu finden? | [`recht-zitat`](recht-zitat/) | `/recht-zitat:pruefen` |

Sie müssen keine Kommandos lernen. Es genügt eine Anfrage in eigenen Worten: „Prüfe die Beweisführung in diesem
Schriftsatz.“

<details>
<summary>Alle Kommandos</summary>

| Skill | Kommandos |
|---|---|
| `recht-grammatik` | `:mehrdeutigkeit` `:zeichensetzung` `:norm` `:umformulieren` |
| `recht-logik` | `:pruefen` `:klausel` `:vergleich` `:norm` `:korrektur` |
| `recht-rhetorik` | `:stresstest` `:status` `:gliederung` `:adressat` `:schriftsatz` |
| `recht-methodik` | `:auslegung` `:analogie` `:relation` `:stil` |
| `recht-beweis` | `:verfahren` `:last` `:vermutung` `:mass` `:angebot` |
| `recht-anspruch` | `:schema` `:aufbau` `:vollstaendigkeit` `:konkurrenz` |
| `recht-agb` | `:abgleich` `:extraktion` `:register` |
| `recht-zitat` | `:pruefen` `:liste` |

</details>

## Wie die Skills prüfen

Bei einer freien Frage wählt die KI ihren Prüfweg selbst. Ein Skill gibt ihn vor. Fehler schließt das nicht aus.

- **Kein Fehler um des Fehlers willen.** Ein Befund muss mehrere Proben bestehen, bevor er gemeldet wird. „Nichts zu
  beanstanden“ ist ein normales Ergebnis.
- **Keine Paragrafen aus dem Gedächtnis.** Hängt ein Schritt von einer Vorschrift oder Entscheidung ab, die nicht
  vorliegt, steht dort `[prüfen: Norm]` oder `[prüfen: Rechtsprechung]`. Die Skills sind angewiesen, keine Fundstelle
  zu erfinden.
- **Ein Befund, ein Skill.** Gehört ein Fund in die Zuständigkeit eines anderen Skills, gibt der Bericht ihn mit einem
  Verweis ab, etwa `[→ recht-logik]`, statt ihn doppelt zu melden.
- **An Prüffällen gemessen.** Die Skills werden an erfundenen Texten gemessen: an fehlerhaften, in denen sie den Fehler
  finden sollen, und an fehlerfreien, an denen sie nichts beanstanden dürfen.

## Installation

Skills sind Anleitungen in Textform, nach denen Ihr KI-Assistent arbeitet: keine Programme, kein Server. Voraussetzung
ist eines der unten genannten Werkzeuge, eingerichtet und mit eigenem Zugang; dafür können beim Anbieter Kosten
anfallen. Sie können einen einzelnen Skill oder alle acht installieren.

**Ohne Kommandozeile**

1. Oben auf dieser Seite „Code“ und „Download ZIP“ wählen und die Datei entpacken.
2. Den entpackten Ordner öffnen, bis Sie die Ordner `recht-…` sehen. Diese vollständig, samt `references/`, in den
   Zielordner Ihres Werkzeugs kopieren. Fehlt er, legen Sie ihn an. `~` steht für Ihren Benutzerordner; für Claude Code
   unter Windows ist der Zielordner also `C:\Users\Ihr Name\.claude\skills`.
3. Das Werkzeug neu starten.

| Werkzeug | Zielordner |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| Codex | `~/.agents/skills/` |
| Microsoft Copilot Studio | kein Ordner, Einrichtung Schritt für Schritt unter [`copilot-studio/`](copilot-studio/), ZIP-Dateien beim [aktuellen Release](https://github.com/Eisengallus/recht-skills/releases/latest) |

**Claude Code unter macOS und Linux**

```bash
git clone https://github.com/Eisengallus/recht-skills.git
mkdir -p ~/.claude/skills
cp -r recht-skills/recht-* ~/.claude/skills/
```

**Claude Code unter Windows (PowerShell)**

```powershell
git clone https://github.com/Eisengallus/recht-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force recht-skills\recht-* "$HOME\.claude\skills\"
```

Danach Claude Code neu starten. Für Cursor ersetzen Sie in den Befehlen `.claude` durch `.cursor`, für Codex durch
`.agents`.

**Zum Ausprobieren** legen Sie den Vermerk aus dem [Beispiel](#so-sieht-das-aus) vor, in Claude Code mit
`/recht-logik:pruefen`, sonst mit der Bitte „Prüfe, ob das Ergebnis aus den Gründen folgt“. Der Bericht sollte die
fehlende Nachfrist nennen.

## Einen ganzen Schriftsatz prüfen

Geben Sie die Kommandos einzeln nacheinander ein:

```
/recht-grammatik:mehrdeutigkeit → /recht-methodik:auslegung → /recht-beweis:last
  → /recht-logik:pruefen → /recht-rhetorik:stresstest
```

Erst der Wortlaut, dann der Weg von der Norm zum Ergebnis, dann die tatsächliche Grundlage, dann der Schluss,
zuletzt die Wirkung auf den Adressaten.

## Vertraulichkeit

Die Skills selbst senden nichts. Ihr KI-Assistent überträgt aber jeden Text, den Sie ihm vorlegen, an den Betreiber des
Sprachmodells. Legen Sie Mandatsunterlagen nur vor, wenn Datenfluss, Auftragsverarbeitung und
Berufsverschwiegenheit (§ 203 StGB, § 43e BRAO) geklärt sind. Sonst verwenden Sie nur vollständig anonymisierte Texte;
auch ein Auszug kann vertraulich sein. Mehr dazu steht in der `README.md` jedes Skills.

## Rückmeldungen

Hat ein Skill etwas übersehen oder zu Unrecht beanstandet?
[Schicken Sie ein kurzes Beispiel](https://github.com/Eisengallus/recht-skills/issues/new/choose), zwei Sätze genügen.
Auch Fragen und Vorschläge sind willkommen. Alle Meldungen sind öffentlich: Verwenden Sie nur erfundene oder vollständig
anonymisierte Texte. Pull Requests nimmt dieses Repositorium nicht an.

## Rechtlicher Rahmen

Die Skills erbringen **keine Rechtsdienstleistung** im Sinne des Rechtsdienstleistungsgesetzes und ersetzen keine
anwaltliche Prüfung. Sie untersuchen den vorgelegten Text und weisen auf Lücken und mögliche Behebungen hin. Ob ein
Hinweis zutrifft und was daraus folgt, entscheidet eine rechtskundige Person.

Ob der Einsatz unter die KI-Verordnung (Verordnung (EU) 2024/1689) fällt, ist für das konkrete
Einsatzszenario zu prüfen. Anwendungen in der Rechtspflege können als Hochrisiko einzustufen sein; das ist
nicht pauschal zu verneinen.

<details>
<summary>Urheberrecht: Was die Skills übernehmen und was nicht</summary>

Gesetze und Gerichtsentscheidungen im Volltext sind gemeinfrei (§ 5 Abs. 1 UrhG). Leitsätze kommerzieller
Anbieter, DIN-Normen und Kommentarliteratur sind urheberrechtlich geschützt. Die Skills übernehmen Leitsätze
nicht und geben Kommentarliteratur nicht wieder. Zulässig sind Paraphrase und Fundstelle. Von DIN-Normen
nennen sie nur Nummer, Titel, Ausgabestand und Abschnitt. Die Beispiele in den Skills sind frei erfunden. Wo
ein Register oder eine Referenz eine Entscheidung nennt, ist es eine echte Entscheidung mit Fundstelle.

</details>

## Lizenz

[MIT](LICENSE) · © 2026 Eisengallus

Die Lizenz erfasst die Texte dieses Repositoriums. Der Name „Eisengallus“, das Signet, die Bilder im Ordner
`assets/` und die Farbpalette sind Kennzeichen und werden von ihr nicht erfasst.

Herkunft: `recht-grammatik`, `recht-rhetorik` und `recht-logik` gehen auf die MIT-lizenzierten Pakete
[pravo-grammatika](https://github.com/sky-magenta/pravo-grammatika),
[pravo-ritorika](https://github.com/sky-magenta/pravo-ritorika) und
[pravo-logika](https://github.com/sky-magenta/pravo-logika) von Sofya Smirnova zurück, `recht-logik` auch auf
[logika](https://github.com/EvilFreelancer/logika) von Pavel Rykov. Sie sind für das deutsche Recht neu
geschrieben und enthalten keinen Text der Vorbilder.

<details>
<summary>Kennzeichen anderer Anbieter</summary>

„Claude“, „Claude Code“, „Anthropic“, „Cursor“, „Codex“, „Microsoft 365 Copilot“ und „Copilot Studio“ sind
Kennzeichen ihrer jeweiligen Inhaber. Sie werden ausschließlich beschreibend zur Angabe der Kompatibilität
verwendet. Eine Verbindung, Unterstützung oder Billigung durch die Inhaber besteht nicht.

</details>
