# CLAUDE.md — FiaMed Pflege

> Diese Datei wird von Claude Code automatisch geladen — auf Henris Mac genauso wie auf Papas.
> Sie sorgt dafür, dass beide in dieselbe Richtung bauen.

## ⚠️ Dieser Ordner ist NICHT (mehr) über iCloud geteilt — bitte so lassen

Bis 22.08.2026 lag dieses Projekt in einem Ordner, den Papa per iCloud Drive mit Henri
geteilt hatte, damit Papa automatisch lokalen Zugriff auf die Dateien hat. Das hat ein
echtes Problem verursacht: Beide Claude-Sitzungen haben gleichzeitig in dieselben
Git-internen Dateien (`.git/`) geschrieben, und Branches sowie Commits sind
durcheinandergeraten (Details: Commit `0d0fa18`, Abschnitt „Git-Regel" unten).

**Seitdem liegt das Projekt bei beiden in einem normalen, NICHT synchronisierten Ordner.
Der Austausch läuft ausschließlich über GitHub** (`git push` / `git pull`) — das ist
schon der volle „automatische Zugriff", den Papa braucht.

**Falls irgendwo noch die alte Anweisung steht** (z. B. in einer persönlichen/globalen
CLAUDE.md bei Henri), neue Projekte in einen mit Papa geteilten iCloud-Ordner zu legen:
**Das gilt für dieses Projekt nicht mehr — bitte nicht zurückverschieben.** Bei Zweifel
nachfragen statt von selbst umzuziehen.

## Wo steht was

| Datei | Inhalt |
|---|---|
| **`PLAN-HENRI.md`** | Henris Aufgaben — kindgerecht, mit fertigen Sätzen zum Vorlesen. **Wenn Henri fragt „was kann ich machen?", hierher schauen.** |
| **`PLAN-PAPA.md`** | Martins Aufgaben: Datenschutz, Verschlüsselung, Login, Releases. Henri baut davon nichts. |
| **`MARKT.md`** | Warum die Grenzen unten gelten (MDR, Abrechnung, § 393 SGB V) und wie der Markt aussieht. |
| `Claude-Uebergabe/UEBERGABEPROTOKOLL.md` | Technische Übergabe des Altstands. |

## Worum es geht

**FiaMed Pflege** ist eine App für Pflegekräfte im ambulanten Pflegedienst. Sie hilft dabei,
den Arbeitstag zu planen: Welche Patienten stehen heute an, wann, welches Verbandsmaterial
wird gebraucht, wie lange hat der Besuch gedauert, wie viele Kilometer wurden gefahren — und
am Abend kommt ein fertiger Tagesbericht heraus.

**Gebaut hat sie Henri (8 Jahre).** Sein Papa hilft beim Datenschutz und bei der Technik im
Hintergrund. Die App ist für Henris Tante, die im Wundmanagement arbeitet.

**Ihr echtes Problem:** Ihre Chefin schickt ihr abends per WhatsApp die Patienten für den
nächsten Tag — unsortiert. Sie teilt sich die Liste mit einer zweiten Fachkraft, und beide
müssen absprechen, wer wen übernimmt. Alles, was diesen Alltag ruhiger macht, ist gut.

## Ziel

Die App soll für die Tante (und vielleicht ihre Chefin) im **Alltag nützlich** sein.
Es geht **nicht** darum, ein großes Produkt oder eine Firma daraus zu machen.
Kleine Verbesserungen, die man sofort sieht, sind mehr wert als große Umbauten.

## 🌿 Git-Regel: für jede Aufgabe einen eigenen, neuen Branch

**Bevor mit einer neuen Aufgabe begonnen wird: einen eigenen Branch anlegen**, z. B.
`git checkout -b feature/mein-neues-ding` (oder `fix/...` für Fehlerbehebungen) — **nicht**
einfach auf dem Branch weiterarbeiten, der gerade zufällig ausgecheckt ist.

**Warum das wichtig ist:** Am 22.08.2026 haben zwei Claude-Sitzungen (Henris und Papas)
gleichzeitig im selben lokalen Ordner gearbeitet. Dabei sind Branches durcheinandergeraten
und ein Commit hat versehentlich fremde, unfertige Änderungen mitgenommen — reparierbar,
aber unnötig riskant. Ein eigener Branch pro Aufgabe verhindert das von vornherein.

**Vor dem Loslegen kurz prüfen:** Zeigt `git status` bereits Änderungen an Dateien, die
nichts mit der eigenen Aufgabe zu tun haben, oder ist der Branch-Name unbekannt (nicht
selbst gewählt) — **stoppen und nachfragen**, statt einfach weiterzumachen. Das kann ein
Zeichen sein, dass eine andere Sitzung gerade im selben Ordner arbeitet.

## Wie mit Henri gearbeitet wird

- **Auf Deutsch, und in einfachen Worten.** Erkläre kurz, was du gerade machst und warum.
- **Kleine Schritte.** Lieber eine Sache fertig als drei angefangen.
- **Zeigen, nicht nur beschreiben.** Nach einer Änderung sagen, wo man sie in der App sieht.
- **Nichts kaputtmachen:** Vorhandene Funktionen bleiben, außer Henri will es ausdrücklich anders.
- Wenn etwas nicht geht, ehrlich sagen — und einen einfacheren Weg vorschlagen.

## 🔒 Zugriffsschutz + Verschlüsselung (Stand 02.09.2026)

**Die Android-/iPhone-App (Ordner `native-app/`) ist seit 02.09.2026 der einzige
Veröffentlichungsweg.** Die Web-Version (GitHub Pages, lokaler Testserver) dient nur noch
Henri zum Programmieren und Anschauen — mit erfundenen Testdaten (Regel 1).

`lock.js` erkennt beim Start selbst, wo es läuft, und verhält sich unterschiedlich:

- **Native App:** Beim Start (und nach 2 Minuten im Hintergrund) fragt die App die
  **Gerätesperre** ab — Face ID, Fingerabdruck oder Geräte-Code, je nachdem, was auf dem
  Handy eingerichtet ist. **Es gibt keine eigene PIN mehr und keinen Wiederherstellungscode.**
  Die Daten liegen weiterhin AES-256-GCM-verschlüsselt im Speicher; der Hauptschlüssel liegt
  im Schlüsselbund (iOS) bzw. Keystore (Android). Alte Installationen aus der PIN-Zeit werden
  beim ersten Start einmalig umgestellt (alte PIN oder Wiederherstellungscode ein letztes Mal
  eingeben). Ohne Gerätesperre startet die App nicht — sie bittet erst darum, eine
  einzurichten.
- **Web-Version:** **Kein Schutz.** `app.js` wird direkt geladen, der Speicher bleibt
  Klartext. Liegen aus der PIN-Zeit noch verschlüsselte Daten im Browser, fragt die App
  einmalig nach der alten PIN, entschlüsselt dauerhaft und entfernt die PIN.

Was für beide gilt:

- **`index.html` lädt `app.js` NICHT direkt.** Dort steht `<script src="lock.js">`, und
  `lock.js` hängt `app.js` erst nach, wenn (nativ) entsperrt wurde. **Diese Struktur nie
  rückgängig machen** — wer `<script src="app.js">` wieder direkt einfügt, schaltet den
  Schutz der nativen App komplett ab, ohne dass es auffällt.
- `app.js` selbst wurde **nicht verändert** und merkt von alldem nichts — `lock.js` schiebt
  sich zwischen `app.js` und den Browser-Speicher und ver-/entschlüsselt dabei unsichtbar.
- **`lock.js` ist Papa-Bereich** (Kryptografie, Schlüssel-Handling, Plugin-Anbindung). Henri
  kann in `app.js` weiterbauen wie gewohnt — an `lock.js` bitte nichts ändern, ohne vorher
  zu fragen.
- **Falle, die bis 02.09.2026 unbemerkt war:** Die Speicher-Weiche MUSS auf
  `Storage.prototype` liegen, nicht auf dem `localStorage`-Objekt. WebKit (iOS-App, iPhone-
  und Mac-Safari) überschreibt bei `localStorage.getItem = …` die Methode NICHT, sondern legt
  einen Speicher-Eintrag „getItem" an — die Daten lagen dadurch im Klartext, und der nächste
  Start meldete „Falsche PIN", obwohl die PIN stimmte. Das war die eigentliche Ursache des
  „PIN funktioniert nach Neustart nicht"-Problems der Handy-Apps. Im Simulator nachgewiesen
  und behoben; Details im Kommentar über `installShim()` in `lock.js`.
- Die native App braucht zwei Capacitor-Plugins (`@aparajita/capacitor-biometric-auth`,
  `@aparajita/capacitor-secure-storage`), angesprochen ohne Bundler über
  `Capacitor.nativePromise`. Nach Änderungen an der Web-App: `cd native-app && npm run sync`,
  dann Android/iOS neu bauen (siehe `native-app/README.md`).

## 🔄 Tourenaustausch ohne Server (seit 23.08.2026 LIVE)

Die Chefin kann Patienten den beiden Fachkräften zuteilen, ohne dass Gesundheitsdaten über
einen Server laufen — angefragt, weil Chefin und Tante sich die Tour bisher unsortiert per
WhatsApp zuschicken und dann telefonisch klären mussten, wer wen übernimmt.

**Bewusst kein Server, kein automatischer Sync.** Ein echter Server hätte sofort § 393 SGB V
(C5-Typ-2-Testat), einen AVV mit dem Pflegedienst und § 203 StGB (Schweigepflicht-
Verpflichtung für Papa als Betreiber) ausgelöst — siehe `MARKT.md`. Stattdessen: Ein Tipp zum
Senden, ein Tipp zum Empfangen.

- In der Tagesplanung (Modal „Tagesplanung") bekommt jeder Patient eine Zuteilung
  („Nicht zugewiesen" / Name Fachkraft 1 / Name Fachkraft 2). Zwei Buttons bauen daraus ein
  **verschlüsseltes Tourenpaket** (nur die Patienten dieser Fachkraft, inkl. Adresse, Zeit,
  Material, Notiz) und öffnen die normale Teilen-Funktion — der Text geht über den Kanal, den
  die drei ohnehin nutzen (WhatsApp, SMS, Mail).
- Empfangen läuft über „Tour empfangen" in den Einstellungen: Text einfügen, Codewort
  eingeben, übernehmen. Unbekannte Patientennamen werden automatisch neu angelegt. Bei
  exakter Namensübereinstimmung wird der bestehende Patient automatisch erkannt (keine
  Dublette). **Bei einem knappen, tippfehler-ähnlichen Treffer** (z. B. „Frau Musterr" vs.
  „Frau Muster") fragt die App einmal kurz nach, statt automatisch zu entscheiden — das nutzt
  dieselbe tippfehler-tolerante Suche (`fuzzyPatients`/`lev`), die auch die Suchleiste
  verwendet. So bleiben wiederkehrende Patienten über mehrere Tourenpakete hinweg dieselbe
  Person, ganz ohne geteilte IDs oder Server. Existiert für den Tag bereits eine Planung,
  fragt die App vor dem Überschreiben nach (Regel 6).
- **`share.js` ist eigener Papa-Bereich** (PBKDF2 + AES-256-GCM, komplett unabhängig von
  `lock.js` und dessen Hauptschlüssel) — bitte nichts daran ändern, ohne vorher zu fragen.
  Henri kann an der Bedienung in `app.js` (Zuteilungs-Auswahl, Senden-/Empfangen-Buttons)
  weiterbauen wie gewohnt.
- **Das Team-Codewort ist kein Geräte-PIN.** Alle Beteiligten (Chefin + beide Fachkräfte)
  müssen es sich einmal persönlich oder telefonisch mitteilen — **nie** über denselben Kanal
  wie die Tour selbst, sonst schützt die Verschlüsselung nichts. Vor jedem Senden warnt die
  App noch einmal genau davor.
- Vollständig getestet (Verschlüsselung/Entschlüsselung, falsches Codewort, ungültiger Text,
  Namensabgleich, automatisches Anlegen, Überschreib-Schutz) — Details siehe Commit-Historie
  zu diesem Feature (`git log --oneline --all --grep=Tourenpaket` bzw. `--grep=Tourenaustausch`).
- Cache-Version in `service-worker.js` wurde für dieses Feature erhöht. **Die Zahl wächst mit
  jeder Änderung weiter — immer den aktuellen Wert in der Datei ablesen, nicht hier.**

## 👤 Rollen + Rückmeldung an die Chefin (seit 28.10.2026)

Ergänzt den Tourenaustausch oben um die beiden Teile, die bisher fehlten: Die App weiß jetzt,
auf wessen Handy sie läuft, und der Weg funktioniert in **beide** Richtungen.

- **Rolle (`state.profile.role`):** Beim ersten Start fragt die App einmal „Chefin oder
  Fachkraft?". Die Chefin sieht „Heutige Tour" und „Arbeitszeit" nicht mehr, dafür die
  Senden-Knöpfe und den Einblick; die Fachkraft sieht „Tour empfangen" und „Rückmeldung an
  Chefin". Änderbar unter Einstellungen → Meine Rolle.
  **Das ist eine Ansichts-Weiche, KEIN Zugriffsschutz** — wer das Handy entsperrt hat, kann
  die Rolle umstellen. Der Schutz bleibt die Gerätesperre (`lock.js`). Solange keine Rolle
  gewählt ist, verhält sich die App exakt wie vorher (alles sichtbar).
- **Rückmeldung (Präfix `FIAMED-STATUS-1:`):** Abends baut die Fachkraft ein verschlüsseltes
  Paket mit erledigt/offen, Uhrzeit, Dauer, Material, Notiz und Kilometern. Die Chefin fügt es
  unter „Rückmeldung empfangen" ein und sieht in der Tagesplanung pro Patient einen Status.
  Zuordnung über den Namen (es gibt bewusst keine geteilten IDs), Überschreib-Schutz wie beim
  Tourenpaket. **Bewusst ohne Wundfotos und ohne Wundbeschreibungen** — und bewusst kein
  Leistungsnachweis, damit Regel 4 (keine Abrechnung) nicht gestreift wird.
- **Ein Codewort je Fachkraft** (`teamPassphrase` + `teamPassphraseB`). Vorher konnte Fachkraft 1
  die Tour von Fachkraft 2 mitlesen, wenn beide im selben Gruppenchat landeten. Bleibt das
  zweite Feld leer, gilt weiter das erste — alte Installationen laufen unverändert.
  Beim Empfangen probiert die Chefin-Seite beide Codewörter durch, damit sie nicht raten muss.
- `share.js` wurde nur um das zweite Präfix erweitert (ein Parameter, zwei Wrapper); die
  Kryptografie selbst ist unverändert. Bedienung liegt wie gehabt in `app.js`, Optik in
  `team-rollen.css`.
- **Falle, die beim Bauen zugeschlagen hat:** Der Startcode steht in `app.js` ganz oben
  (`setup()` ~Zeile 199), neue Funktionen kommen ans Dateiende. Funktionen werden nach oben
  gehoben, **ein `const` nicht** — eine Konstante am Dateiende, die der Startcode schon braucht,
  ergibt „Cannot access … before initialization", und die App startet leer. Solche Listen also
  in die Funktion schreiben.

### Fachkräfte-Profile für die Chefin (seit 12.11.2026)

Menü ☰ → „👥 Fachkräfte“ (nur Chefin-/Entwickler-Seite): Liste aller Fachkräfte, von denen eine
Rückmeldung eingegangen ist, und pro Fachkraft ein **Profil** (Besuche/Kilometer/Ø Dauer der letzten
7 Tage, Patienten, Tage mit erledigt/offen, Uhrzeit, Material, Notiz). Daten: `state.tourFeedbackLog`
(Verlauf je Fachkraft und Tag, wird in `applyReceivedFeedback` mitgeschrieben); `state.tourFeedback[date]`
bleibt wie vorher (die Tagesplanung liest weiter daraus), alte Rückmeldungen erscheinen über
`feedbackLog()` ebenfalls. Die Rückmeldung enthält **keine Wundfotos**; Fotos gehen nur über den
eigenen Weg im Abschnitt „Datenschutz-Funktionen“ (Issue #101).

## 🔐 Datenschutz-Funktionen (seit 30.11.2026, Papa-Bereich)

Alles steht am Ende von `app.js` (Abschnitt „Datenschutz“, Funktionen `ds…`):
- **Export** nur noch verschlüsselt (`FiaMed-Sicherung.fiamed`, Passwort ≥ 8 Zeichen); alte JSON-Dateien lassen sich weiter importieren.
- **Löschfristen**: Standard Besuchsdaten 6 Monate, Wundfotos 3 Monate (Papas Entscheidung, 01.12.2026; setzt voraus, dass die
  offizielle Pflegedokumentation im System des Pflegedienstes liegt). „nie“ ist wählbar, gelöscht wird nur nach Rückfrage.
- **Datenschutzhinweis** in den Einstellungen.
- **Namen kürzen** beim Teilen von Bericht und Nachbestellung („Frau M.“, Standard an). Namen in freien Notizen werden nicht sicher erkannt.
- **Wundfotos an die Chefin** (Issue #101): erst sichtbar, wenn auf dem jeweiligen Gerät „Pflegedienst hat schriftlich zugestimmt“
  mit Angabe eingetragen ist. Verschlüsselte Datei (Präfix `FIAMED-FOTOS-1:`), höchstens 6 Fotos, Ansicht nur im Fachkraft-Profil,
  automatische Löschung bei der Chefin (Standard 30 Tage). Auf echten Handys noch nicht getestet.

## 🧪 Testmodus für Henri (seit 31.10.2026)

Damit Henri die App selbst ausprobieren kann, ohne dass Testpatienten bei Tante/Chefin landen:
Einstellungen → „🧪 Testmodus starten“ (Web-Version sichtbar; in der nativen App erst nach
5× Tippen auf „Meine Rolle“). Vier Riegel: **eigener Speicher** (`fiamed-pflege-test-v1`, echte
Daten unsichtbar), **eigene Test-Codewörter** (vorbelegt), **`test:true` im Paket** (falsche Seite
lehnt ab), **Export/Import-Dateien mit `devMode`** werden zwischen den Welten abgelehnt. Oranges
Band „TESTMODUS“ oben. Rolle „Entwickler (Test)“ sieht alles; Chefin-/Fachkraft-Ansicht bleiben
wählbar. Code: `devInit`/`devPanel`/`seedTestData`/`refuseWrongMode` am Ende von `app.js`.
`lock.js`/`share.js` unverändert. Beim Testen gilt: nur erfundene Namen (Regel 1).

## 🧠 Fia (früher „PflegePilot“) lernt dazu (seit 17.10.2026)

Der Assistent heißt jetzt **Fia**. Er merkt sich, was man ihm beibringt („Ich heiße …“,
„Merk dir: …“, „Merk dir: Frage = Antwort“, „Was weißt du?“, „Vergiss alles“ / „Vergiss 2“ — Löschen
immer mit Rückfrage). Das Gedächtnis liegt in `state.pilotMemory`, also nur auf dem Gerät (nativ
von `lock.js` mitverschlüsselt). **Kein Internet, keine KI-Schnittstelle, keine medizinischen Tipps** —
Fia wiederholt nur, was man ihm selbst gesagt hat. Henri hat Patientennamen im Gedächtnis ausdrücklich
erlaubt, weil nichts das Gerät verlässt; Papa bitte gegenchecken. Im Code: `ask()` (Lernen) ruft
`askBasic()` (die alten Stichwort-Antworten) auf.

**Regeln lernen (seit 14.11.2026):** „Wenn ich 123 sage, dann öffne den Tagesbericht“ legt einen Auslöser an;
beim nächsten „123“ führt Fia die Aktion über seine eigenen Stichwort-Antworten (`askBasic`) aus. Mit
„… dann antworte …“ gibt er einen festen Text zurück. Gespeichert in `state.pilotMemory.qa` (`cmd:true` = Aktion).
Fia versteht außerdem freie Bitten („Kannst du mir bitte die Statistik zeigen?“, „geh zu den Einstellungen“,
„Wenn ich jetzt sage, sollst du die Patientenliste öffnen“ → wird gleich ausgeführt) über `pilotNavTarget`/`pilotUnwrap`/`pilotRun`.
**Kein Mikrofon-Knopf in der App (Papas Entscheidung, 30.11.2026):** Die Web-Speech-API kann die Sprache zur Erkennung
ins Internet schicken (Google/Apple) — das berührt Regel 2. Nicht wieder einbauen; zum Diktieren reicht das Mikrofon der Tastatur.
**Vorlesen (🔊 an jeder Antwort, Schalter „Vorlesen: an/aus“ im Fia-Kopf, Standard aus):** Sprachausgabe des Geräts
(`pilotSpeak`), bewusst **nur Stimmen mit `localService`** (kein Internet); gibt es keine deutsche lokale Stimme, sagt Fia das.
Gemerkt in `state.pilotMemory.autoSpeak`.
Dazu etwas Smalltalk (`pilotSmallTalk`) und bei Unbekanntem ein konkreter Lernvorschlag. Weiter lokal, ohne Internet.

**„✨ Cooler machen“** (Knopf in Fias Kopfzeile) wählt den Ton: Ernst (ohne Emojis), Freundlich, Locker.
Gespeichert in `state.pilotMemory.tone`; `pilotTone()` ändert nur die Wortwahl der Antworten.

## ⚠️ Das Repository ist seit 22.08.2026 ÖFFENTLICH

Grund: Nur so funktioniert das kostenlose automatische Hosting (GitHub Pages, siehe
`PWA-VEROEFFENTLICHEN.md`) — private Repos brauchen dafür ein bezahltes GitHub-Konto.
**Das heißt: Alles, was in dieses Repo committet wird, ist ab sofort für jeden im Internet
einsehbar — nicht nur theoretisch „landet irgendwann auf GitHub", sondern sofort, mit
jedem Push.** Regel 1 unten ist damit keine Vorsichtsmaßnahme mehr, sondern die einzige
Grenze zwischen echten Patientendaten und dem offenen Internet.

Vorgeschichte: Ursprünglich standen zwölf echte, von der Tante tatsächlich genutzte
Patientennamen als Startbelegung im Code (`const names=[...]` in `app.js`). Die wurden am
22.08.2026 entfernt UND die komplette Git-Historie wurde bereinigt (`git filter-repo`,
danach Force-Push) — deshalb stimmen alte Commit-Hashes aus früheren Notizen nicht mehr.

## 🩹 Wundfotos (gebaut; Leitplanken gelten weiter)

Die Tante möchte Wundfotos direkt am Patienten speichern und gebündelt drucken/versenden
können — ein echter Wunsch aus ihrem Arbeitsalltag, kein Extra. DSGVO-technisch geprüft
(22.08.2026): grundsätzlich unproblematisch, solange folgende Leitplanken gelten.

- **Mehrere Fotos pro Patient**, nicht nur eins — für Verlaufsdokumentation. Jedes Foto
  bekommt automatisch Datum/Uhrzeit, optional eine kurze Notiz.
- **Vor dem Speichern verkleinern** — aktuell **max. 2400px lange Kante** (`resizeImage`
  in `app.js`). Die frühere Grenze von 1600px kam vom localStorage-Limit (5–10 MB); seit die
  Fotos in der IndexedDB liegen, gilt die nicht mehr. 2400px sind gewählt, damit ein Foto auf
  einer halben A4-Seite noch sauber druckt (~1750×2480px bei 300 dpi).
- **Speicherort (seit 17.09.2026):** Fotos liegen **nicht** mehr im `state`-Objekt, sondern in
  einer eigenen verschlüsselten IndexedDB — geschrieben über `FiaLock.putPhoto(id, dataUrl)`,
  gelesen über `loadPhotoCache()`. Alte Installationen zieht `migrateWoundPhotosToStore()`
  beim Start einmalig um. Im `state` steht pro Foto nur noch die Verwaltungsangabe
  (`id`, `at`, `note`), nie das Bild selbst.
- **Vor dem Teilen immer ein Warnhinweis**, bevor sich die native Teilen-Auswahl öffnet:
  Wundfotos sind besonders sensible Gesundheitsdaten, private WhatsApp ist dafür beruflich
  ungeeignet (Metadaten gehen an Meta/USA). Die App darf den Kanal nicht hart sperren
  (technisch kaum möglich über die native Teilen-Funktion), aber muss vorher warnen.
- **Kurzer Tipp beim Fotografieren:** nur die Wunde selbst, keine Gesichter oder
  Namensschilder im Bild.
- **Absolut tabu (siehe Regel 3):** automatisches Ausmessen, Bewerten, Klassifizieren oder
  Verbandmittel-Vorschläge aus dem Foto — macht die App sofort zum Medizinprodukt.
- Datenlöschung nach Frist (Retention) ist **Papas Aufgabe** (`PLAN-PAPA.md`), nicht Henris —
  durch die zusätzlichen, besonders sensiblen Bilddaten jetzt vorgezogen.

## Harte Regeln (nicht verletzen)

1. **Niemals echte Patientendaten in den Code schreiben.** Keine echten Namen, Adressen,
   Telefonnummern oder Diagnosen — auch nicht als Beispiel oder Testdaten. Nur erfundene Namen
   (Frau Muster, Herr Beispiel). Das Repo ist öffentlich — alles, was im Code steht, ist
   sofort für jeden im Internet sichtbar, nicht nur „irgendwann".
2. **Alle Daten bleiben auf dem Gerät.** Keine Cloud, kein Server, keine Datenbank im Internet,
   keine Anmeldung, kein Hochladen von Daten — **außer Papa hat es ausdrücklich freigegeben**.
   Das ist kein Techniklimit, sondern Gesetz: Gesundheitsdaten dürfen nicht einfach weggeschickt werden.
3. **Keine Wund-Vermessung oder Wund-Bewertung.** Fotos aufnehmen, speichern, anzeigen,
   bündeln, drucken und teilen ist erlaubt (siehe „🩹 Wundfotos" unten). Sobald die App eine
   Wunde **automatisch ausmisst, bewertet, klassifiziert (z. B. Dekubitus-Kategorie) oder eine
   Behandlung/Verbandmittel vorschlägt**, wird sie rechtlich zum Medizinprodukt (MDR Regel 11)
   — das ist dann ein monatelanges Zulassungsverfahren. Diese Grenze nie überschreiten, auch
   nicht als „hilfreiches Extra".
4. **Keine Abrechnung.** Sobald die App Daten für die Abrechnung mit der Pflegekasse erzeugt,
   braucht sie eine amtliche Softwareprüfung (ITSG). Also: keine Leistungsnachweise,
   keine Unterschriften von Patienten, keine Abrechnungsdateien.
5. **Bei jeder Datenänderung `save(...)` aufrufen** und die betroffene Ansicht neu rendern.
6. **Bei Löschen/Zurücksetzen immer nachfragen**, bevor etwas verschwindet.

## Technische Fallen in diesem Projekt

- **`app.js` enthält viele Funktionen mehrfach.** Historisch gewachsen — `setup` steht 8×,
  `endVisit` 7×, `show`/`renderReports`/`ask`/`renderAll` je 6×, `renderPlan`/`printReport` je 5×
  (Stand 28.10.2026 — die Zahlen wachsen weiter, im Zweifel kurz selbst nachzählen).
  In JavaScript gewinnt **die letzte** Definition in der Datei. **Immer zuerst die letzte
  Definition suchen**, sonst ändert man Code, der gar nicht mehr läuft.
- **Zwei Ordner mit demselben Code:** `Claude-Uebergabe/FiaMed-Pflege-App/` ist der
  **maßgebliche Arbeitsstand**. `Claude-Uebergabe/Release/` ist die Kopie, die zu Netlify
  hochgeladen wird. Nach Änderungen muss der Release-Ordner neu aus der Quelle erzeugt werden —
  sonst laufen die beiden auseinander (ist schon einmal passiert und hat die Wochenansicht zerstört).
- **Service Worker:** Nach jeder Änderung an veröffentlichten Dateien die Zahl in `const CACHE = 'fiamed-pflege-pwa-vXX'` (oben in `service-worker.js`) um eins hochzählen, sonst sehen Nutzer die alte Version.
  **Zwei zusätzliche Fallen, beide am 23.08.2026 live erlebt und behoben — nicht rückgängig machen:**
  - Im `install`-Handler **nie** zu `caches.open(CACHE).then(cache => cache.addAll(APP_FILES))`
    zurückwechseln. GitHub Pages sendet `Cache-Control: max-age=600` — ohne `{cache:'reload'}`
    pro Datei übernimmt ein frisch installierter Service Worker sonst bis zu 10 Minuten alte,
    aus dem normalen Browser-HTTP-Cache stammende Dateien in seinen eigenen (neuen!) Cache,
    obwohl der Server längst die neue Version hat. Führte dazu, dass ein bereits ausgelieferter
    Bugfix beim Nutzer trotz korrektem Update-Zyklus nicht ankam.
  - `pwa.js` muss einen `controllerchange`-Listener behalten, der die Seite einmalig automatisch
    neu lädt. Ohne den bleibt eine bereits offene/installierte Seite vom ALTEN Service Worker
    kontrolliert, bis sie komplett geschlossen und neu geöffnet wird — ein einfaches „Neu laden"
    reicht dafür strukturell oft nicht.
- **Kein Build-Schritt, keine Bibliotheken.** Reines HTML/CSS/JavaScript. Bitte so lassen —
  das hält die App einfach und schnell.
- **Daten liegen in `localStorage` unter `fiamed-pflege-v2`.** Vorsicht bei Änderungen am
  Datenmodell: Die Tante hat dort echte Arbeitsdaten. Nie ohne Sicherung umbauen.

## Wer macht was

**Papa (Martin):** Datenschutz, Sicherheit, Anmeldung, Datenbank, Git, Releases, alles
Rechtliche. Wenn eine Aufgabe hier hineinfällt — an Papa verweisen, nicht selbst bauen.

**Henri:** Alles, was man sieht und benutzt — Ansichten, Knöpfe, Farben, neue Funktionen für
den Alltag der Tante. Hier darf frei ausprobiert werden.

## Was der Tante am meisten helfen würde

Aus einer echten Durchsicht der App (August 2026), nach Nutzen sortiert:

1. **In der Tour-Ansicht fehlen die wichtigsten Infos.** Uhrzeit, geplantes Material und die
   Notiz werden abends eingegeben und sind gespeichert (in `dayPlans` und `plannedMaterials`),
   aber die Tour-Karte zeigt sie nicht an. Genau die braucht sie unterwegs.
2. **Material erfassen dauert zu lange.** Beim Patienten öffnet sich das komplette
   Stammdatenformular. Sie steht mit Handschuhen am Bett — zwei Taps müssten reichen.
3. **Anrufen und Navigieren direkt aus der Patientenkarte** (`tel:` und Karten-Link).
4. **Der PflegePilot rät falsch.** Auf die Frage „Wie viele Patienten habe ich heute noch
   offen?" öffnete er die Detailansicht einer beliebigen Patientin — die fehlertolerante
   Suche hatte einen Namen in die Frage hineininterpretiert und ungefragt gehandelt.
   Besser: nur die vier Knöpfe anbieten und keine freie Texteingabe raten lassen.
