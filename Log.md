# Architektur- und Entscheidungslog

## 2026-08-09 — D-001: Korrektheit ist spezifikationsrelativ

**Entscheidung:** Die Sprache behauptet keine absolute Korrektheit außerhalb expliziter Spezifikationen und Annahmen. `verified` bedeutet, dass der Kernel einen Beweis für den angegebenen Vertrag akzeptiert.

**Mathematische Begründung:** Ein Programm kann nur bezüglich einer formalen Relation zwischen Eingabe und Ausgabe korrekt sein. Aus `p ⊨ S` folgt nicht, dass `S` die tatsächliche menschliche Absicht vollständig beschreibt.

**Folge:** Jeder Release-Bericht muss bewiesene Eigenschaften und Annahmen getrennt zeigen.

## 2026-08-09 — D-002: Totaler Kern, partielle Operationen explizit

**Entscheidung:** Der Proof Core ist total. Erwartbare partielle Operationen liefern algebraische Fehlerwerte oder verlangen einen Beweis ihrer Vorbedingung.

**Begründung:** Totale Funktionen sind kompositionaler zu beweisen. Versteckte Exceptions oder Traps zerstören die einfache Bedeutung von Funktionsverträgen.

**Folge:** Kein `panic` im reinen Core. `Partial` ist ein sichtbarer Effekt und reduziert ohne Zusatzbeweis die Assurance.

## 2026-08-09 — D-003: Arithmetikdomänen werden getrennt

**Entscheidung:** `Nat` und `Int` besitzen mathematische Semantik. Maschineninteger besitzen explizite `checked`, `proved`, `wrap` und `sat` Operationen.

**Begründung:** Ein globaler Überlaufmodus macht lokale Terme kontextabhängig. Getrennte Operatoren geben jedem AST-Knoten genau eine Semantik.

**Folge:** Standardcode wrappt niemals still. Bewiesene Checks können nach Kernelprüfung entfallen.

## 2026-08-09 — D-004: Division durch null und `MIN/-1`

**Entscheidung:** `div.checked` liefert `Err DivZero` beziehungsweise `Err Overflow`. `div.proved` verlangt `NonZero` und bei signed Maschinenintegers den Ausschluss von `MIN/-1`.

**Begründung:** Damit ist Division total oder ihre Definitionsdomäne ist Teil des Typs. Beide Varianten sind formal eindeutig und erzeugen keine plattformabhängigen Traps.

**Folge:** Ein konstantes ungültiges `div.proved` ist ein Compile-Fehler; `div.checked 1 0` ist ein gültiger Ausdruck mit Ergebnis `Err DivZero`.

## 2026-08-09 — D-005: Kanonische Präfixsyntax

**Entscheidung:** Die erste Syntax ist ein einzelnes, geklammertes Präfixformat. Keine Präzedenz, kein syntaktischer Zucker und keine implizite Überladung im Core.

**Begründung:** Der Parsebaum ist direkt aus der Tokenfolge erkennbar. Alpha-Äquivalenz wird durch De-Bruijn-Indizes und globale Hashreferenzen kanonisiert.

**Verworfene Alternative:** rein numerische Opcodes. Sie sparen möglicherweise Bytes, verschlechtern aber vor einer Messung voraussichtlich Modellverständnis, Diagnose und Reparatur.

## 2026-08-09 — D-006: Dependent Types plus affine Ressourcen

**Entscheidung:** Der Kern kombiniert abhängige Typen für funktionale Korrektheit mit Multiplizitäten für Ressourcen und Capabilities.

**Begründung:** Curry-Howard modelliert logische Verträge; lineare/affine Logik modelliert Verbrauch und Exklusivität. Beide adressieren unterschiedliche Fehlerklassen und sind gemeinsam nötig.

## 2026-08-09 — D-007: Kein Vertrauen in Agenten oder Solver

**Entscheidung:** Agenten und Solver liefern Kandidaten. Nur ein kleiner deterministischer Kernel akzeptiert Beweise.

**Begründung:** Synthesequalität beeinflusst Vollständigkeit und Geschwindigkeit, nicht Soundness. Der Checker muss wesentlich einfacher als der Generator sein.

## 2026-08-09 — D-008: Übersetzung wird bewiesen oder validiert

**Entscheidung:** Proof-Core-Korrektheit allein genügt nicht für Binärkorrektheit. Compilerpässe sind allgemein bewiesen oder erzeugen konkrete Translation-Validation-Zertifikate.

**Begründung:** Ein korrekter Quellterm kann durch einen fehlerhaften Optimierer oder Backendpass verfälscht werden.

## 2026-08-09 — D-009: TDD für den Fabrik-Bootstrap

**Entscheidung:** Die erste Implementierung von Parser, Kernel, Compiler und Fabrik wird mit TDD, Fuzzing, Property- und Differential-Tests gebaut. Formale Beweise werden schrittweise ergänzt.

**Begründung:** Vor dem selbstverifizierten Bootstrap existiert noch keine vollständige Beweisinfrastruktur. Tests liefern schnelles Feedback, ersetzen aber keine spätere formale Vertrauensreduktion.

**Folge:** Erzeugte A2+-Programme benötigen für bewiesene Eigenschaften keine klassischen Unit-Tests. Systemgrenzen und nicht modellierte Eigenschaften bleiben test- oder messpflichtig.

## 2026-08-09 — D-010: Working name und Versionsstatus

**Entscheidung:** `LLM-Language` ist nur der Projektname. Die Dokumente tragen `v0.1-draft` und sind noch kein stabiler Sprachstandard.

**Folge:** Namen, Mnemonics und konkrete Core-Calculus-Auswahl bleiben bis zum P0-Prototyp änderbar.

## 2026-09-08 — MVP-Abgrenzung, Status: Architekturvorschlag

**Anlass:** Sonny fragt nach dem MVP der neuen Sprache. Die folgenden Einträge dokumentieren den empfohlenen Umsetzungsschnitt; sie behaupten keine Implementierung oder ausgeführten Tests. Die Entscheidungen D-001 bis D-010 bleiben bestehen. Die breite v0.2-Liste aus der Projektübersicht wird in P0 und nachfolgende Erweiterungen aufgeteilt.

**Ausführlicher Entwurf:** [MVP P0 — Verifizierte Funktionen und Reparaturschleife](https://app.notion.com/p/3d52a8c323a2819687a1c1e385f9e6f8).

### D-011: Durchgängiger P0 für reine, totale Funktionen

**Vorschlag:** CLI mit JSON-Ein- und Ausgaben. Ein unveränderlicher Vertrag führt über Kandidatensynthese, Prüfung, Gegenbeispiel und begrenzte Reparatur zu einem kernelgeprüften Core, der im Referenzinterpreter ausgeführt wird. Erstes Beispiel: Kontingentfreigabe als Minimum aus Anfrage und Verfügbarkeit.

**Sprachumfang:** Bool, mathematisches Int, unveränderliche Werte, let, if, Vergleiche, boolesche Verknüpfungen, Addition, Subtraktion und Multiplikation mit Integerkonstanten. Nichtrekursive Funktionen innerhalb einer unit, leere Effektmenge, Multiplizität `*`, quantorenfreie lineare Verträge. Rekursionszyklen und nicht unterstützte Operatoren werden abgewiesen. Bool und Int bleiben auch in einer Python-Implementierung strikt getrennt.

**Mathematische Begründung:** Ein endlicher Core mit azyklischem Aufrufgraphen ist strukturell terminierend. Lineare Integerarithmetik begrenzt die Beweissuche; allgemeine nichtlineare Integerarithmetik ist unentscheidbar. Quelle: [Z3 Arithmetic](https://microsoft.github.io/z3guide/docs/theories/Arithmetic/).

**Abgrenzung:** Nat, I64, Result und die beschlossenen Division-/Overflow-Operatoren folgen in P1. Abhängige Typen, affine Ressourcen, Arrays und nachweislich terminierende Iteration bleiben Ausbauziele. P0 implementiert nur ein ausgewiesenes Fragment, keine neue abweichende Gesamtsemantik.

### D-012: Belegprüfung ist Teil der MVP-Abnahme

**Vorschlag:** Z3 bleibt untrusted und sucht Gegenbeispiele sowie Belegkandidaten. `UNSAT` allein führt nicht zu `proved`. Der kleine Kernel prüft den Vertrag relativ zum exakt gebundenen Core; er rekonstruiert Typen, symbolische Auswertung und Verpflichtungen selbst. Eine extern gelieferte Formel darf nicht ungeprüft als Programmbedeutung gelten.

**Erster Zertifikatsumfang:** Boolesche Fallunterscheidung mit geprüfter Abdeckung, Gleichheitsumformungen und lineare Widerspruchsbelege. Exakte rationale Koeffizienten kombinieren normierte Ungleichungen zu einem Widerspruch. Integer-Striktheit wird korrekt normiert. Nicht unterstützte Integralschlüsse oder Solverbeweisformen bleiben `unverified`.

**Mathematische Begründung:** Nichtnegative Linearkombinationen gültiger Ungleichungen bleiben gültig. Widerspruch über der reellen Relaxation schließt auch ganzzahlige Lösungen aus; die Umkehrung wird nicht behauptet. Vollständigkeit des ersten Zertifikatsformats für alle linearen Integerprobleme ist kein P0-Ziel. Der Kernel muss die gesamte Herleitung einschließlich Zweigabdeckung prüfen.

**Vertrauensgrenze:** Der Bootstrap-Kernel ist Teil der TCB; Tests machen seine Implementierung nicht selbst formal bewiesen. Das ist ein eingeschränkter Vorläufer des geplanten Proof Core. Ein bereits implementierter vollständiger Checker für das interne Z3-Beweisformat wird nicht vorausgesetzt.

### D-013: Ausführung des geprüften Core und ehrliche Assurance

**Vorschlag:** Referenzinterpreter statt nativem Backend im MVP. Host-Eingaben werden typvalidiert und auf die Vorbedingung geprüft. Interpreter, Python-Runtime, Betriebssystem und Hardware bleiben dokumentierte Annahmen. Endliche mathematische Auswertung garantiert kein unbegrenztes physisches RAM.

**Begründung:** Jeder zusätzliche Übersetzungspass vergrößert die Lücke zwischen bewiesenem Core und ausgeführtem Artefakt. P0 vermeidet diesen Pass, beweist dadurch aber nicht die Implementierung des Interpreters.

**Folge:** Ziel ist A2 innerhalb des P0-Profils. Ohne Target-Validierung und vollständigen Build-Sealer keine A3-/A4-Behauptung. Ein Manifest bindet Profil, Vertrag, Core, Zertifikat und Checker-Version; es ersetzt keine Beweise.

**Kanonisierung:** De-Bruijn-Binder und normalisierte Literale bleiben gesetzt. P0-interne Aufrufe verwenden Deklarationsindizes; externe Hashreferenzen folgen mit Imports. Inhalts-Hashes werden domänengetrennt ohne eigenes Hashfeld berechnet, um Selbstreferenz zu vermeiden. Die Deklarationsreihenfolge muss deterministisch sein.

### D-014: Unveränderliche Verträge und nachvollziehbare Fehler

**Vorschlag:** Der Syntheseprozess erhält keine Schreibrechte auf Vertrag oder Prüfer. Er darf Körper und Belegkandidaten ändern. Jeder Versuch bindet die exakten Artefakte; jede Änderung invalidiert die alte Freigabe. Für die erste Demo höchstens drei Kandidaten je Aufgabe, zusätzlich explizite Zeit- und Größenbudgets.

**Diagnosen:** `invalid`, `counterexample`, `unverified`, `proved`; leere Vertragsdomänen werden als `contract_empty` gesondert gemeldet. Ein erfüllendes konkretes Eingabebeispiel wird für die MVP-Demo nachgerechnet. `ensures true` bleibt gemäß v0.1 zulässig, wird aber nicht als substantieller Funktionsnachweis dargestellt. `unknown`, Timeout oder abgelehntes Zertifikat liefern keine Freigabe.

**Mathematische Begründung:** Der Nachweis lautet für alle Eingaben: Vorbedingung impliziert Nachbedingung des ausgewerteten Core. Eine widersprüchliche Vorbedingung macht diese Aussage trivial; nur Obergrenzen lassen unter Umständen die bedeutungslose Nullfunktion zu. Daher verlangt die Kontingentdemo zusätzlich, dass das Ergebnis einer der beiden Eingaben entspricht. Zusammen mit beiden Obergrenzen legt dies das Minimum fest.

**Beispiel, nicht ausgeführter Solverlauf:** Der falsche Körper `requested` verletzt bei requested=7 und available=3 die Verfügbarkeitsgrenze. Solver-Gegenbeispiele müssen später im Referenzinterpreter nachgerechnet werden.

### D-015: Beweis-Gate vor Modellintegration

**Vorschlag:** Reihenfolge: (1) Parser/Core/Typen/Interpreter, (2) Verträge und Gegenbeispiele, (3) Zertifikatskernel, (4) ein Modelladapter und Reparaturschleife. Der anspruchsvollste Teil ist die Soundness der Belegprüfung, nicht die Modellauswahl.

**Abnahme:** Zehn Golden Programs: Identität, Minimum, Maximum, Betrag, Clamp, nichtnegative Differenz, Intervallüberschneidungslänge, Kontingentfreigabe, gestaffelte Ganzzahlgebühr und boolesche Zugangsregel. Korrekte Referenzprogramme müssen akzeptiert, Gegenbeispiele validiert, gefälschte Belege und veraltete Bindungen abgelehnt werden. Die Reparaturdemo hält den Vertrag konstant. Kein universelles Lösungsversprechen für drei Modellversuche.

**Prüfstrategie:** TDD mit pytest, Type Hints, Ruff und Typchecker für die Implementierung; Property-Tests für Kanonisierung, Binder, deterministische Auswertung und Arithmetik; strukturiertes Fuzzing für Parser und Checker. Tests bleiben für den Fabrik-Bootstrap erforderlich. Bewiesene Eigenschaften erzeugter Funktionen brauchen keine redundanten klassischen Unit-Tests.

**Messung:** Erfolgsquote, Modelltoken, Reparaturversuche, Prüfzeit, Gesamtzeit und tatsächlich angefallene Kosten. Tokenoptimalität von S-Expressions wird nicht vorausgesetzt. Die Modellintegration nutzt einen vorhandenen Zugang, dessen tatsächliche API-Nutzbarkeit separat geprüft wird. Keine neue Subscription und kein eigenes Modelltraining als MVP-Voraussetzung.

### D-016: Geometric Reasoning bleibt Hintergrundidee

**Status:** Explizite Nutzervorgabe aus diesem Gespräch.

**Entscheidung:** Sophontics Ansatz beeinflusst die MVP-Architektur vorerst nicht. Ein späterer Synthesemechanismus darf ausgetauscht werden, sofern Verträge, Prüfer und Akzeptanzkriterien unverändert bleiben.

## 2026-09-08 — Architekturreview mit zwei Subagents

**Auftrag:** Erneutes Gesamtreview und Diskussion mit zwei Subagents. Beteiligte: Lead-Architekt, `formal_semantics_review` und `compiler_factory_review`. Alle neun v0.1-Dateien, dieser aktuelle Log und der neuere P0-MVP wurden einbezogen. Befunde: [Reviewbericht](REVIEW-2026-09-08.md). Präzisierungen: [P0-Addendum](specs/06-P0-REVIEW-AMENDMENTS.md).

**Status:** Die folgenden technischen Entscheidungen konkretisieren den Entwurf. Keine Compilerimplementierung, bestandene Test-Suite oder formaler Soundness-Beweis wird behauptet. Das Addendum hat für P0 Vorrang vor widersprechenden älteren Formulierungen.

### D-017: Autoritativer Contract-AST statt Vertrauen in den Elaborator

**Entscheidung:** Profil, Signaturen, Parameterreihenfolge und Verträge werden als kanonische Baseline eingefroren und vom TCB-Parser/Checker selbst rekonstruiert und typgeprüft. Kandidaten dürfen nur Körper und Zertifikate liefern. Keine generative Autoren-Elaboration in der P0-Beweiskette.

**Begründung:** Aus einem Beweis für einen elaborierten Satz folgt nicht, dass dies der beabsichtigte ursprüngliche Satz ist. Ein Elaborator könnte `ensures result=x` in `true` verwandeln. Hashbindung allein verhindert dies nicht. Der Schritt von menschlicher Absicht zum autorisierten Contract-AST bleibt sichtbar spezifikationsabhängig.

**Alternative:** Source→Core-Übersetzung gleich separat beweisen oder validieren. Für P0 unnötiger Zusatzumfang; später erforderlich, wenn die Garantie ausdrücklich den Autorentext einschließen soll.

### D-018: Geschlossener Zertifikatsumfang cert-v0

**Entscheidung:** Der Checker erzeugt alle Verpflichtungen und booleschen Zweige selbst. Zertifikate liefern gebundene Blatt-IDs und nichtnegative rationale Gewichte für ganzzahlige lineare Zeilen. Akzeptanz verlangt exakt verschwindende Variablenkoeffizienten und eine negative kombinierte Schranke. Keine erfundenen Prämissen, ausgelassenen Zweige, neuen Cut-Atome, GCD-/Rundungsschlüsse oder Gleitkommatoleranzen.

**Mathematische Begründung:** Nichtnegative Kombinationen von `a_i*x <= b_i` mit `Sum(lambda_i*a_i)=0` und `Sum(lambda_i*b_i)<0` ergeben einen Widerspruch. Ganzzahlige Striktheit wird vorab exakt normiert. Aufrufvorbedingungen sind eigene Pflichten; bloße Inlining-Korrektheit der äußeren Nachbedingung genügt nicht.

**Diskussion:** Der Lead korrigierte die zuerst zu allgemeine Aussage, `2*x=1` sei mit linearen Belegen nicht schließbar: Ein zusätzlicher Split `x<=0`/`x>=1` würde genügen. Erst die gemeinsam beschlossene Einschränkung auf vorhandene VC-Atome macht dies zu einem erwarteten unvollständigen Fall. Freie Splits bleiben eine mögliche spätere, separat versionierte Erweiterung.

### D-019: Beweis, Vertragsdomäne und Laufstatus getrennt

**Entscheidung:** `proved` beschreibt den Core-Vertrag. `domain_nonempty` verlangt einen konkret geprüften Zeugen; `contract_empty` einen akzeptierten Unerfüllbarkeitsbeleg; andernfalls `domain_unknown`. Konkrete Ausführung meldet separat Rückgabe, Eingabefehler, Ressourcenende oder Hostfehler.

**Begründung:** Fehlende Evidenz für Erfüllbarkeit ist keine Evidenz für Unerfüllbarkeit. Ein vakuoser Beweis zählt nicht als erfolgreiche MVP-Demo; ein Host-Budgetabbruch widerlegt dagegen nicht automatisch abstrakte Terminierung.

### D-020: Geordnete P0-Deklarationen und explizite Binder

**Entscheidung:** P0 erhält Deklarationsreihenfolge und erlaubt nur Aufrufe früherer Deklarationen. Damit entfällt dort die allgemeine Abhängigkeitssortierung aus v0.1. `result` ist ein separater Nachbedingungsplatz; `let` erweitert nur den Körperkontext. Verträge bleiben frei von Funktionsaufrufen.

**Begründung:** Streng absteigende Aufrufindizes geben eine endliche Auswertungsstruktur. Geordnete ASTs vermeiden unnötige Permutationskanonisierung und Indexdrift. Präzise Kontextregeln sind Voraussetzung korrekter Substitution und Gegenbeispiele.

### D-021: Verlustfreier Integertransport und identischer Ausführungs-Core

**Entscheidung:** JSON transportiert mathematische Integer als typisierte kanonische Dezimalstrings, rationale Gewichte als exakte Brüche. Bool bleibt getrennt. Prüfung und Ausführung verwenden dieselben unveränderlichen Core-Bytes bzw. denselben geprüften AST. Keine Wiederverwendung von Freigaben nach Artefaktänderungen.

**Begründung:** JSON-Zahlen können in üblichen Adaptern auf binary64 reduziert werden; `9007199254740993` ist dann nicht exakt. Ein geprüftes Artefakt kann außerdem durch nachträgliches Neuladen einer veränderten Datei ersetzt werden. Weder Rundung noch Dateiaustausch darf die Bindung brechen.

### D-022: P0 bestätigt; Gesamtsprachkern und A3/A4 bleiben spätere Arbeit

**Entscheidung:** D-011 bis D-015 bleiben der Umsetzungsschnitt, ergänzt um D-017 bis D-021. Zuerst präzise Grammatik und Operatorregeln, danach Parser/Interpreter, Verpflichtungen, Zertifikatsprüfung und Golden-Fixtures, zuletzt Modelladapter. Keine neue Subscription, UI, Backend- oder Proof-Assistant-Pflicht für P0.

**Begründung:** Der spezialisierte Checker begrenzt die gleichzeitig zu lösenden Soundness-Fragen. Abhängige Typen mit Ressourcen und Erasure, Corekursion, FFI und Translation Validation brauchen eigene Modelle. Der A2-Anspruch bleibt profil- und TCB-relativ; ein Review ist kein Beweis.

**Später zu korrigieren:** Das v0.1-Divisionsbeispiel enthält einen I64/Int-Vergleich ohne Konversion und unvollständige Beweisbinder. P1 muss toward-zero-Semantik ausdrücklich gegenüber SMT-LIB-Division abbilden. Diese Punkte werden nicht stillschweigend als gültige Golden Programs übernommen.

## 2026-09-08 — P0-MVP umgesetzt und abgenommen

**Auftrag:** Sonny beauftragt die vollständige MVP-Umsetzung mit einem Agent Swarm. Definition of Done: Das erste Hello-World-Programm wurde tatsächlich von Agenten in der neuen Sprache geschrieben, geprüft und ausgeführt.

**Beteiligte:** Lead sowie `mvp_core`, `mvp_proof`, `mvp_factory`, `mvp_examples`, `mvp_security` und `hello_synthesis`. Getrennte Implementierung, Gegenprüfung und Integration; Agentenkonsens ersetzt keinen Beleg.

### D-023: Konkrete P0-Implementierung v0.2.0

**Umgesetzt:** Python 3.12, strenger Präfixparser, unveränderlicher Core, Bool/Int-Typprüfung, De-Bruijn-Binder, reine lineare Arithmetik, Rückwärtsaufrufe, Vor-/Nachbedingungen und Referenzinterpreter. Dateien `(spec p0 ...)` und `(candidate p0 ...)` sind getrennt. Der CLI bietet `check`, `run`, `hello` und `factory`.

**Folge:** Die konkrete Grammatik in `docs/P0.md` des Projektpakets präzisiert den früheren Syntaxvorschlag. Strings, I/O-Effekte, Nat/I64/Result und der breite v0.1-Sprachkern sind keine stillschweigend implementierten P0-Eigenschaften.

### D-024: cert-v0.1 und exakter früher Widerspruch

**Umgesetzt:** Solverfreie Rekonstruktion aller Pflichten im Checker; Z3 liefert ausschließlich untrusted Integerzeugen und rationale Farkas-Gewichte. Hashbindung umfasst Profil, unveränderlichen Vertrag und Kandidaten; fehlende, zusätzliche oder manipulierte Belegteile werden abgewiesen.

**Integrationsbefund:** Das echte Hello-World-Programm überschritt zunächst die Zweiggrenze. Eine interne Regel schließt jetzt konstante negative Schranken sowie exakt entgegengesetzte vollständige Koeffizientenvektoren mit negativer Schrankensumme. Dies sind die bereits zulässigen Farkas-Regeln mit Gewichten 1 beziehungsweise 1,1, keine neuen Cuts oder Prämissen. Programm und Spezifikation blieben unverändert. Eine zuvor fehlschlagende Regression besteht nun; Negativfälle mit Summe null und verschiedenen mehrdimensionalen Vektoren bleiben offen.

### D-025: Ressourcen- und Hostgrenzen sind explizit

**Umgesetzt:** Größen-, Baumtiefen-, Parameter-, Integer-, Schritt-, Zweig- und Zertifikatsbudgets; ein globales Solver-Suchbudget von standardmäßig drei Sekunden; höchstens drei Factory-Versuche. Verifikations-, Domänen- und Ausführungsstatus sind getrennt. JSON-Integer werden als kanonische Dezimalstrings transportiert, Bool bleibt strikt separat.

**Grenze:** Die Factory-Deadline wird zwischen synchronen Schritten geprüft. Eigene Python-Provider sind vertrauenswürdige Hostplugins, keine hart isolierten Fremdprozesse. Der HTTP-Adapter begrenzt Socketoperationen und Antwortgröße, lehnt Redirects und eingebettete URL-Credentials ab und akzeptiert HTTP nur für explizite Loopback-Adressen. Physische Ressourcen und die Python-TCB sind nicht formal bewiesen.

### D-026: Echte Agentensynthese und Reparatur nach Gegenbeispiel

**Ausgeführt:** `hello_synthesis` schrieb `examples/hello/hello.ll` aus dem festen Vertrag. Der Interpreter berechnete zwölf Zeichencodes, der Host gab exakt `Hello World\n` aus. Es gibt keinen hart codierten Text-Fallback im Host.

**Ausgeführt:** Ein absichtlich fehlerhafter Kontingentkörper erzeugte das nachgerechnete Gegenbeispiel requested=1, available=0, result=1. Der Agent erhielt diese Diagnose und schrieb den korrigierten Körper mit einem Aufruf des Minimum-Helfers. Die Factory akzeptierte den zweiten Kandidaten bei unverändertem Vertrags-Hash; Ausführung 7,3 ergab 3.

**Herkunft:** Originalauftrag, Feedback, Agentenquellen, Hashes und Ergebnisse sind in `evidence/` protokolliert. Die wiederholbare Demo nutzt diese echten Antworten als Replay. Der Modelladapter wurde über echte lokale HTTP-Anfragen getestet; kein kostenpflichtiger externer API-Aufruf wird behauptet. Modelltoken und Sitzungskosten sind mangels Hostmetrik nicht ausgewiesen.

### D-027: Tatsächlich bestandene Abnahme

**Ergebnis:** 178 Tests bestanden in 8,65 Sekunden, Ruff ohne Befunde, strenge mypy-Prüfung ohne Befunde in zwölf Quelldateien. Alle zehn Golden Programs sind akzeptiert, 58 Beispielauswertungen stimmen. Hello World und Reparaturdemo bestanden. Das gebaute Wheel wurde isoliert installiert und führte das Agenten-Hello-World erfolgreich aus.

**Umgebungsbefund:** Der native mypy-Build verursachte schon beim Start SIGBUS. Die Typprüfung lief erfolgreich mit den unveränderten Python-Sourcen derselben installierten mypy-Version; keine Typregel wurde dafür abgeschaltet. Die Abnahmeprüfung verwendet explizite Fehler und bleibt unter `python -O` wirksam.

**Belege:** `docs/ABNAHME.md`, `evidence/validation.json`, `evidence/wheel-smoke.json` und `evidence/acceptance/` im vollständigen Projektpaket `LLM-Language-MVP-v0.2.0.zip`.

### D-028: P0 abgeschlossen; Assurance bleibt TCB-relativ

**Entscheidung:** Die vom Nutzer gesetzte Definition of Done ist erfüllt. Quellstand, Abhängigkeitspins, Beispiele, Tests, Dokumentation, Wheel und lokaler Git-Verlauf werden als ausführbarer Meilenstein bereitgestellt. Ein Git-Commit und Datei-Hashes sind kein A4-Siegel.

**Reichweite:** `proved` bestätigt den P0-Core-Vertrag relativ zur dokumentierten TCB. Die Implementierung des Checkers und Interpreters ist nicht formal bewiesen. Nächster Ausbau ist P1 mit Nat, I64, Result und expliziter Division-/Overflow-Semantik; kein offener P1-Punkt verhindert die erreichte P0-Abnahme.

### D-029: Webprofil vor Implementierung spezifiziert

**Entscheidung:** Der Nutzer priorisiert einen Fullstack-Compiler und eine echte Browser-/DB-Anwendung. Vier Experten diskutierten Sprache, Zielarchitektur, Security und unabhängige Abnahme. Der Lead fror `docs/W1-SPEC.md` und `docs/W1-PLAN.md` vor dem ersten Implementierungsstand ein. w1 ist ein begrenztes persistentes Formularprofil; P0 bleibt semantisch unverändert.

### D-030: Ein Quellprogramm, drei Zielbereiche

**Umgesetzt:** `.llapp` deklariert Textspeicher, Lese-/Schreibaktionen und Widgets. Der Python-Compiler erzeugt React-Oberfläche, TypeScript-API, D1-Adapter und Drizzle-Schema. Vinext/Vite und Drizzle bilden den nachgelagerten Zielbuild. Keine manuell separat geschriebene Hello-Demo ersetzt diese Codegenerierung. Ein eigener Session-Agent schrieb Hello und eine zweite Anwendung mit zwei Speichern.

### D-031: Persistenz und Trustgrenzen

**Entscheidung:** Ein Slot enthält den letzten vollständigen String. Initialtexte sind nur Eingaben, keine DB-Seeds. Gebundener UPSERT RETURNING, UTF-8-Bytegrenzen, striktes JSON und Same-Origin-Schreibprüfung sind implementiert. Plattformseitiger privater Sitezugriff schützt die Bereitstellung; w1 selbst besitzt keine Benutzerkonten. Statische Prüfung und Tests verleihen w1 keinen P0-Beweis und kein A3-/A4-Siegel.

### D-032: Browserbefund verbessert den Generator

**Befund und Fix:** Ein Klick direkt nach einem Reload konnte vor React-Hydration verloren gehen. Der Generator erzeugt nun bis zur Clientbereitschaft deaktivierte Eingaben und Buttons sowie eine zusätzliche Request-Sperre. Regression zuerst fehlgeschlagen, nach Generatoränderung bestanden; die Site wurde aus unveränderter Agentenquelle neu kompiliert.

### D-033: w1-Definition-of-Done erfüllt

**Ausgeführt:** 297 Tests bestanden, unabhängige Runtime-Suite mit erzeugter Drizzle-Migration, Ruff/mypy/TypeScript/ESLint und Vinext-Zielbuild erfolgreich. Chrome speichert und lädt echte Texte, einschließlich Leerstrings und Unicode. Reload und Neustart des Preview-Servers erhalten den Datenbankwert. Das isoliert installierte Wheel kompiliert beide Agentenquellen; die Hello-Artefakte stimmen byteweise mit der Site überein. Private Bereitstellung erfolgreich bestätigt. Einzelheiten und Prüfgrenzen stehen in `docs/W1-ABNAHME.md`.

### D-034: Sichtbarer Abruf und lokale Anzeigenleerung, w2-Eintragsspeicher

**Nutzeranforderung:** Neue DB-Abrufe auch bei gleichem Text erkennen; nur Anzeige leeren; mehrere gespeicherte Texte nach ihren Anfängen auswählen.

**Umsetzung:** w2-Spezifikation vor Implementierung festgehalten. `store` in w2 sammelt unveränderliche Einträge; w1 ersetzt weiterhin einen Einzelwert. Neues `clear`-Widget mit statisch geprüftem Outputverweis. Generierte UI mit Textanfang-Auswahl, Pagination, Uhrzeit und Abrufnummer; generierte API mit App-/Slotbindung und idempotentem POST. Additive Migration übernimmt den vorhandenen w1-Wert und behält die alte Tabelle. Quellprogramm: `examples/web/hello-history.llapp`, vom Lead aus der ursprünglichen Agentenquelle erweitert. HTML/JS der Site wird unverändert aus dem Compiler übernommen.

**Prüfung:** 12 neue SQLite-/Compiler-Regressionen zunächst RED, dann GREEN; insgesamt 309 Tests erfolgreich mit tatsächlich erzeugter Drizzle-Migration. Ruff, mypy, TypeScript, ESLint und Zielbuild erfolgreich. Chrome bestätigt Übernahme, mehrere neue Einträge, Auswahl des vollständigen Texts, lokale Leerung ohne DB-Löschung und erneut veränderte Abrufbestätigung. Die UUID-Erzeugung wurde nach einem Browserbefund auf `crypto.getRandomValues` mit RFC-4122-Version-/Variantbits umgestellt; damit funktionieren die Tests auch im internen HTTP-Preview. Webprofil, Decoder und Server-Autorisierungsgrenzen bleiben explizit; keine formale Beweiszertifizierung von w2.

### D-035: Wirtschaftlicher Nutzen bleibt eine zu messende Hypothese

**Bewertung:** Für die einzelne Demo ist kein Kostenvorteil gegenüber konventioneller Entwicklung mit Framework und KI nachgewiesen. 16 Zeilen Anwendungsquelle stehen 1.769 Zeilen Web-Compiler/Vorlagen gegenüber; Zeilenzahlen sind keine Kostenquote. Token-/API-Kosten und ein kontrollierter Vergleich fehlen. Wiederverwendung und begrenzte Agentenentscheidungen bieten Potenzial, zusätzliche Sprachextensionen und Werkzeugpflege verursachen Kosten. Keine Behauptung vollständig bewiesener Webprogramme oder automatisch günstigerer Modelle.

**Empfehlung:** Gleiche Aufgaben, Qualitätskriterien und KI-Unterstützung auf konventionellem Python-Stack, direkt auf dem bisherigen Zielstack und mit Factory vergleichen. Kostenmodell, Rechenbeispiel mit ausdrücklich hypothetischen Stunden und Messplan: `docs/KOSTEN-NUTZEN.md`.

### D-036: Bibliotheksfähige allgemeine Sprache geplant, 2026-09-09

**Auftrag und Umfang:** Sonny beauftragt eine Expertengruppe mit der Planung der Fortentwicklung für unterschiedliche Fullstack-Anwendungen und Bibliotheken. Vier Fachagenten untersuchen Semantik, Pakete, Compiler und Web-/DB-Sicherheit; ein fünfter prüft den konsolidierten Plan. Diese Runde ändert Dokumentation, keine Compilerimplementierung und keine Bereitstellung.

**Grundlage:** Tatsächlicher v0.4.0-Quellstand `c54d3d92a9c830b73ddc1c1da3545b1508e63fdb`, anfangs sauberer Arbeitsbaum. Historische 309 Tests sind dokumentierte Release-Evidenz, in dieser Planung nicht neu ausgeführt. Lokaler Log und persistenter Log v6 waren vor Ergänzung bytegleich.

### D-037: Neues allgemeines Profil a1, alte Semantik bleibt gebunden

**Entscheidung:** P0/w1/w2 bleiben erhalten. Arbeitsname des allgemeinen Profils: a1; Paketformat unabhängig pkg1. Neue Fachfunktionen sollen normale Bibliotheksprogramme sein. Kern enthält allgemeine Typen, Funktionen, Effekte und typisierte UI-/Query-/Actionprimitive; kein Booking-/CRM-/Shop-Opcode.

**Begründung:** w2 besitzt feste Widgetklassen und koppelt `read` an eine Auswahloberfläche. Allein Imports würden die Ausdrucksmächtigkeit nicht generalisieren. w1-Ersetzen und w2-Anhängen dürfen durch Refactoring nicht verwechselt werden. Neue Grundfähigkeiten brauchen weiterhin explizite Semantik-/Targetversionen.

### D-038: Lokale Pakete mit expliziten Verträgen, Gesamtprüfung zuerst

**Entscheidung:** M1 beginnt mit deklarativem Manifest, expliziten Exports/Imports, exakten Pins, transitiven Inhaltsbindungen und einem deterministischen DAG-Linker. Keine Registry, Downloads im Build, Buildhooks oder beliebigen Compilerplugins. Quellen werden einmal als begrenzter unveränderlicher Snapshot eingelesen. Öffentliche Exportnamen sind Teil der API, private Binder werden kanonisiert.

**Mathematische Begründung:** P0-Zertifikate gelten für einen vollständig geordneten Core. Linken verändert Aufrufindizes und Bindungen; alte Teilzertifikate lassen sich deshalb nicht ungeprüft zusammensetzen. M1 rekonstruiert Source-/Vertrags-/Exportbindung und prüft anschließend das ganze verknüpfte P0-Programm erneut. Parametertausch, falscher Provider oder abgeschwächter gelinkter Vertrag muss unabhängig am Linkcheck scheitern.

### D-039: Modulare Nachweise sind ein eigener Ausbau

**Entscheidung:** Echte Beweiswiederverwendung später nach einer spezifizierten Assume/Guarantee-Regel. Caller beweist callee.requires, darf nur die nachgeprüfte callee.ensures verwenden; konkrete Implementierungen und transitive Annahmen werden gebunden. Keine zirkulären Vertragsannahmen.

**Begründung:** Identischer Schnittstellenhash beweist keinen neuen Bibliothekskörper. Anfangs konservative Gesamtneuprüfung. Später können unveränderte Callerbelege nur bei identischer verwendeter Schnittstelle und erneut akzeptiertem Provider erhalten bleiben. Neue strukturelle Checkerregeln erweitern ausdrücklich die TCB.

### D-040: Allgemeine Daten, begrenzte Generics und exakte Semantik

**Entscheidung:** a1 erhält unveränderliche Records, Varianten, Option/Result, bounded Text/List, explizite Funktionen und begrenzte Monomorphisierung. Nichtrekursiver Graph und budgetierte Iteration zuerst. Nat als Verfeinerung; nominale Identitäten. P0-Int bleibt mathematisch. Targetcode nutzt exakte Integerdarstellung und kanonischen Wirecodec; SQL-Einengung ist geprüft.

**Arithmetik-/Textentscheidung:** Geplantes Int-divmod ist euklidisch, geplante i64.div_checked truncating mit Null-/MIN/-1-Fehler; Operationen werden unterschiedlich benannt. Keine UB-/Wrap-Abkürzung. Text bezeichnet gültige Unicode-Skalarwerte ohne NUL mit expliziter UTF-8-Bytegrenze und ohne implizite Normalisierung. Allgemeine Multiplikation/Division erweitert nicht automatisch die Farkas-Beweisfähigkeit. P0-Auswertungsreihenfolge und Fehler bleiben erhalten.

### D-041: Compiler bleibt Python, Referenztarget bleibt TypeScript/D1

**Entscheidung:** Kein zweiter Backendstack. Gemeinsame Typ-/Symboltabelle verbindet kleine Pure-, UI-, Action- und Schema/Query-IRs. Die heutigen Parser bleiben zunächst kompatible Eingänge; Emitter werden inkrementell entkoppelt. `build._ir` ist heute nur eine AST-Serialisierung und wird nicht als bereits vollwertige allgemeine IR ausgegeben.

**Begründung:** Der vorhandene React/Vinext/TypeScript/Drizzle/D1-Pfad funktioniert bereits. Eine Python-Server-Neuentwicklung würde gleichzeitig zusätzliche Semantik- und Integrationsgrenzen einführen. Browser erhalten weiterhin HTML/CSS/JavaScript; neue Sprache benötigt keine Browsererweiterung.

### D-042: Effekte, Orte und Fremdadapter sind reale Vertrauensgrenzen

**Entscheidung:** pure/client/server, transitive Effektprüfung, hostvergebene opake nicht serialisierbare Capabilities. Importe erteilen keine Rechte. HTTP-Antworten sind explizite Projektionen, Browserdaten erzeugen keinen authentischen Principal. Ein tatsächlicher Authadapter gehört zur CRM-Abnahme.

**Grenze:** Eigene Bibliotheken laufen durch unsere Prüfungen. Fremd-TS-/JS-/Python-Code benötigt einen expliziten Adapter, Codec, Fehler-/Budgetvertrag und Integrationsabnahme. Eine Effektannotation sandboxed diesen Code nicht; er ist vertrauenswürdig vorausgesetzt oder tatsächlich zu isolieren. Python ist kein lokales Importformat des vorhandenen TS-Targets.

### D-043: Globale DB-Invarianten benötigen atomare Pläne

**Entscheidung:** Query-Algebra umfasst gebundene Parameter, explizite Projektion/Joins, Aggregation mit definierter Leerwert-/Integersemantik und begrenzte sortierte Seiten. Mandantenpolicies wirken vor Aggregation/Pagination und im atomischen Mutationsschritt; zusammengesetzte FKs sichern Beziehungen.

**Mathematische Begründung:** `I(s) ∧ Pre(s,i) ∧ T(s,i,s') ⇒ I(s') ∧ Post(s,i,s')` beweist einen modellierten Schritt. Reale Konkurrenzsicherheit verlangt einen dazu passenden DB-Commit. Eine geladene Seite ist kein vollständiger Zustand. Erster Buchungsentwurf nutzt aktuelle Summe aktiver Reservierungen und ein bedingtes SQL-Statement; redundanter Zähler ist nicht nötig.

**Konkreter Reviewbefund:** Null Treffer bei einem Conditional UPDATE sind kein SQL-Fehler und lösen keinen Batch-Rollback aus. Abhängige Mutationen und unveränderliche Befehlsbestätigung müssen wirksam atomar gekoppelt sein. D1-Pläne, die das nicht tragen, werden abgelehnt. Idempotenz bindet App/Tenant/Actor/Aktion/Parameter und bleibt auch bei Replay nach Stornierung korrekt. D1-Targetprobe bereits M3; vollständige Buchungsabnahme M4.

### D-044: Getrennte Assurance und vollständige Artefaktbindung

**Entscheidung:** Typprüfung, unterstützter Vertragsbeweis, getestete Übersetzung, tatsächliche formale Translation Validation, Integration und Integrität bleiben getrennt. Ein erforderlicher fehlender Nachweis blockiert; Agenten dürfen weder Baseline noch Lockfile oder Prüfpolicy zur Reparatur abschwächen.

**Begründung:** Heutiges verify_build bindet generierte Compilerdateien, nicht automatisch den externen Starter, npm-Lock, endgültigen Worker oder angewendetes SQL. Geplant sind zwei Ebenen für Compiler- und Releaseartefakte. Hashes beweisen Herkunft/Integrität, nicht semantische Korrektheit. Formale Übersetzungsprüfung beginnt später beim begrenzten reinen Teil mit unabhängiger Zielsemantik.

### D-045: Meilensteine und messbare Bibliotheksflexibilität

**Entscheidung:** M0 Baseline/Norm; M1 lokale P0-Bibliotheken; M2 allgemeine Daten/Funktionen; M3 History aus Bibliotheken und generische Web-/DB-Primitiven; M4 mandantenfähiges CRM und konkurrenzsichere Buchung; M5 neue Domänenvariante bei eingefrorenem Compiler/Runtime/Adapter; M6 gezielte weitere Integrationen und modulare Beweiswiederverwendung.

**Abnahme:** M1 verlangt zwei Programme mit gemeinsamer Bibliothek und transitiver Abhängigkeit, deterministische Ausgaben aus zwei Workspacepfaden sowie feindliche Import-/Linkfälle. M5 verbietet neue Parser-/Emitter-/Host-Sonderfälle und Ad-hoc-Fremdcode; geänderte App-/Bibliotheksquellen müssen CRM und Buchungsvariante erzeugen. Browserstände, echte Target-/DB-Tests, Migration und Fault-Injection werden konkret protokolliert. WebKit ist keine automatische Safari-Abnahme. Die Umsetzung folgt RED → GREEN → REFACTOR.

**Planungsartefakt:** `LLM-Language-Weiterentwicklungsplan.md`, einschließlich Architekturdiagrammen, Dateiplan, Syntaxillustrationen, Risiken, Primärquellen und Definition of Done. Fachbeiträge und unabhängiges Review werden im zugehörigen Planungspaket archiviert. Keine neue Compiler-Version und kein vollständiger Webbeweis werden mit dieser Dokumentation behauptet.

### D-046: Unabhängiges Gesamtplanreview präzisiert kritische Grenzen

**Übernommene Korrekturen:** M1 erhält ein separates Source-to-Core-Bindungsgate samt unabhängiger Rekonstruktion; unveränderliche Snapshots und transitive Importe sind Pflicht. Atomare Receipts und D1-Nulltrefferverhalten werden vor Buchungsabnahme spezifiziert. M2 bekommt einen konkreten generischen Mehrconsumerfall mit negativen Typ-/Kapazitätstests.

**Aggregationsgrenze:** Kapazität zählt alle aktiven Buchungen eines Events, obwohl öffentliche Benutzerlisten nur eigene Zeilen zeigen dürfen. Dafür erhält die Serveraktion eine ausdrückliche Invarianten-Aggregationsfähigkeit. Eine ownergefilterte SUM würde unterzählen und überbuchen; Mehrbenutzertest ist Pflicht. Die allgemeine Lesepolicy darf nicht blind auf interne Invarianten übertragen werden.

**Treibergrenze:** JavaScript-Number-Präzision gilt auch für DB-Bindings/Rückgaben. Erste D1-Numerik bleibt im sicheren Integerbereich; große Int/I64 werden exakt als Decimaltext transportiert/gespeichert und besitzen dort zunächst keine numerischen SQL-Operatoren. Grenztests um 2^53 und I64-Min/Max müssen exakte Werte oder Ablehnung vor Mutation bestätigen. Ein späteres BigInt-Cast kann vorherige Rundung nicht reparieren.

**Reviewabschluss:** Der unabhängige Reviewer hat R1–R6 nach der Korrektur erneut geprüft und auf Planungsebene geschlossen. Keine Implementierungstests ausgeführt. Drei neue Notion-Unterseiten dokumentieren den Plan: Sprache/Bibliotheken `3d62a8c3-23a2-81a7-b3a4-e1dc29156c59`, Compiler/Webarchitektur `3d62a8c3-23a2-8182-8c2d-de8b101cad74`, Meilensteine/Abnahme `3d62a8c3-23a2-81d7-9d2a-c82da101af70`.

## 2026-09-13 — GitHub-Synchronisierung des vorhandenen Compilers

GitHub enthielt v0.2.0; lokal lagen w1/w2 bis v0.4.0 sowie der Weiterentwicklungsplan
im Commit 3af0b8b vor. Die fehlenden Dateien werden auf dem bestehenden GitHub-Verlauf
aufgebaut; MIT-Lizenz und englische Projektzusammenfassung bleiben erhalten.
Die v0.2.0-Archivmetadaten und das historische Bundle bleiben als solche gekennzeichnet.
Keine Änderung der Sprachsemantik. Erneute Prüfung: 309 Tests bestanden (14,26 s),
Ruff erfolgreich. Vorher wurde der fehlende Python-Interpreter-Verweis der lokalen
virtuellen Umgebung wiederhergestellt. Keine erneute Browser-/Deploymentabnahme.

## 2026-09-13 — Verständliche Projektübersicht

Die README erklärt Ziel, Beispiel und Entwicklungsablauf ohne vorausgesetztes
Compilerwissen. Ein Mermaid-Ablaufplan und der vorhandene Browser-Screenshot
veranschaulichen den Weg zur Anwendung und das Ergebnis. Technische Befehle,
Sprachdetails und Archivhinweise sind nach docs/TECHNICAL-GUIDE.md verschoben.
Bestehende Beweisgrenzen und der Unterschied zwischen Umsetzung und Planung
bleiben ausdrücklich erhalten. Reine Dokumentationsänderung.

## 2026-09-13 — Englische README

Die einfache Projektübersicht einschließlich Ablaufplan und Bildbeschreibung wurde
für internationale GitHub-Leser ins Englische übertragen. Die derzeit deutsche
Demooberfläche und technische Dokumentation sind als solche gekennzeichnet.
Funktionsumfang, Beweisgrenzen und Planungsstatus bleiben erhalten.

## 2026-09-13 — Repository-Einstieg und Veröffentlichung vorbereiten

Englischer Schnellstart, 30-Sekunden-GIF aus echten Compiler-Ausgaben,
Beitragsleitfaden, Bug-Vorlage, Release-Notes und Outreach-Entwürfe ergänzt.
Compiler, Dateiintegrität und P0-Demo erneut ausgeführt; Ausgabe in
docs/launch/validation.json. Keine Änderung der Sprache. Die GIF erklärt
aufgezeichnete Ergebnisse und ist keine Bildschirmaufnahme. Topics sind bereits
passend gesetzt. About-Aktualisierung und GitHub-Release bleiben mangels passender
Connector-Aktionen offen; keine Community-Nachricht wurde versandt.


## 2026-09-20 — KPDL für LLM-Language mit eigener Rechteinhaberschaft

Auf ausdrücklichen Wunsch des Projektinhabers wird main auf eine
projektbezogene KPDL-1.1-Fassung für LLM-Language umgestellt. Alleiniger
Rechteinhaber in dieser Fassung ist Marc-Dennis Haberland. Titel und Kennung
KPDL-1.1-LLM-Language unterscheiden die Anpassung vom fremden Originaltext.
Projektbezeichnung, Softwareumfang und gemeinsame Zustimmungsregeln wurden
in Deutsch und Englisch an die alleinige Rechteinhaberschaft angepasst.
Umsatzschwellen, Entgelte, Evaluationszeitraum, Forschungsregelung und übrige
Nutzungsbedingungen folgen der KPDL-1.1-Vorlage. Der Text bleibt ein
Lizenzentwurf ohne behauptete anwaltliche Prüfung.

NOTICE, README, Beitragshinweise und Paketmetadaten entsprechen dieser
Entscheidung. Bisheriger MIT-Text und Urhebervermerk bleiben zur historischen
Zuordnung erhalten. Keine Änderung der Sprachsemantik oder Compilerquellen.

Validierung: Wheel und Quellarchiv erfolgreich gebaut; Lizenz-/Hinweisdateien
und Paketmetadaten geprüft, alleiniger Rechteinhaber in beiden Sprachfassungen,
Zahlenwerte der Gebühren-/Evaluations-/Forschungsabschnitte unverändert. Kein
Compiler-Code-Diff. Build meldet bekannte Deprecation-Hinweise zur mit
setuptools>=68 kompatiblen Lizenzmetadaten-Syntax. git diff --check bestanden.

## 2026-09-20 — M0: Kompatibilitätsbasis vor Modulen (Issue #12)

Entscheidung: `specs/M0-BASELINE.md` erklärt die implementierten P0-/w1-/w2-Verträge
zur verbindlichen Ausgangsbasis; frühe Visionstexte schalten keine zusätzlichen
Sprachfähigkeiten frei. Referenzstand ist `149553a` (0.4.0). Eingecheckte
Hash-/Kanonisierungswerte und Webmanifeste in `tests/fixtures/m0-v1.json` schützen
historische Beispiele, Spezifikationen und bereits vorhandene Belege.

Begründung: Ein aktuell erzeugter Hash verglichen mit einem zweiten aktuell
erzeugten Hash entdeckt gemeinsame Implementierungsdrift nicht. Festgeschriebene
Referenzen plus unabhängige Prüfung historischer Zertifikate und bestehende
Verhaltens-/SQLite-Tests prüfen unterschiedliche Fehlerklassen. Der Hash bindet
Bytes; der rekonstruierende Checker begründet die formale Aussage.

Diagnosen erhalten additive `diagnostic-v1`-Felder für phase/code/span/symbol.
Die Phase ist eine definierte Fehlerkategorie; unbekannte Koordinaten/Symbole
werden nicht erfunden. Bisherige Fehlercodes, P0-Pfade und Webspans bleiben
erhalten. Die Diagnoseergänzung verändert weder kanonische Quellen noch
Zertifikate, Hashverfahren oder Laufzeitsemantik.

TDD: Drei neue Diagnosevertragstests zuerst rot (fehlende Felder an P0-, Web-
und CLI-I/O-Grenze), danach grün. Zusätzliche Tests prüfen direkte Reports,
Fehlerkategorien und Zertifikatsablehnung. Günstiger Worker ergänzt eingefrorene
Kompatibilitäts- und Fehlereinbringungstests; unabhängiger Review prüft Lücken.
CI führt Pytest/Ruff/Mypy unter Python 3.12/3.13 und Node 24 für PRs und main aus.
M1 setzt diese gemergte grüne Basis voraus; Profile/Checker werden hier nicht erweitert.

Abnahme lokal: 351 Tests bestanden; Ruff und Mypy (20 Quelldateien) ohne Befund.
Vier kontrollierte Fehlereinbringungen decken Quellen-/Hashdrift, akzeptierte alte
Zertifikate und akzeptierte Fremdprofile ab. Reviewbefund zu unvollständigen
verschachtelten Factory-Diagnosen mit eigenem RED-Test reproduziert und behoben.
Historische WebError-Spans und bisher span-lose CLI-I/O-Diagnosen explizit getrennt
dokumentiert. GitHub-Matrix und Merge werden am Pull Request nachgewiesen.
Nachreview: Eingehende Diagnosefelder dürfen schema/phase nicht überschreiben;
ungültige span/symbol/message-Werte werden normalisiert. Eigenen RED-Test
nachgewiesen, danach vollständige Suite grün.

## 2026-09-20 — M1: pkg1-Quellen, DAG-Linker und Source-to-Core-Gate (#13–#15)

Vor Implementierung wurden PKG1-SPEC, PKG1-LINKING und PKG1-ACCEPTANCE im
separaten Commit 37472f7 eingefroren. Die M0-Basis 9ba73e1 bleibt unverändert.
Die Modulhülle bildet explizite Namen/Imports/Exports auf P0-Funktionsplätze ab;
Verträge und Körper bleiben getrennte Quellen, exact-version-Dependencies werden
lokal in einem autorisierten Lock gebunden. Kein neuer P0-Fachopcode.

Parser, Resolver, Linker und unabhängiger Linkcheck sind separate Module. Der
Linker ändert nur call-Indizes. Der Checker rekonstruiert Provider-/Exportidentität,
Vertrag, Quellkörper und Parameter-/Binderzuordnung ohne Aufruf des Linkers.
Erst nach dieser Prüfung zählt der unabhängige cert-v0.1-Gesamtbeleg. Ein selbst
konsistent neu gehashtes, korrekt bewiesenes anderes Programm bleibt abgelehnt.

Mathematische Begründung: Aus einem Beweis über Zielprogramm C folgt keine
Aussage über autorisierte Quelle S ohne überprüfte Relation zwischen S und C.
Die strukturelle Relation erhält jede Ausdrucksform und jeden Binder; ausschließlich
Funktionsreferenzen werden durch eine rekonstruierte Export-/Slotabbildung ersetzt.
Ihre Python-Implementierung gehört zur TCB; ein formaler Beweis des Checkers
selbst oder ein A3/A4-Siegel wird nicht behauptet.

TDD und günstige Worker: Parser/Resolver und Linker getrennt umgesetzt; Bindungs-
tests zunächst wegen fehlender Implementierung rot. Integration deckte voreilige
lokale P0-Prüfung importierter Calls auf; korrektes Prüfen nach Providerauflösung
behebt sie. Gemeinsamer Bytezähler/Readcache, no-follow-Komponententraversierung,
O_NONBLOCK/FIFO-Ablehnung und globale AST-Budgets verhindern Pfad-/Budgetumgehung.
Reviewbefund zu permutationsabhängigen Zyklusdiagnosen zuerst rot reproduziert,
mit sortierter Graphtraversierung behoben. Private vs. unbekannte Exports haben
unterschiedliche stabile Diagnosen; Negativfall zuerst nachgewiesen.

Abnahme lokal: 414 Tests bestanden, Ruff und Mypy (27 Quelldateien) grün.
CLI-Anleitung tatsächlich ausgeführt: locked → linked → proved → returned,
Minimum(7,3)=3; Bound-Hash c219d9cf575e9ad2ad97cc2c5ee131e5c7e713263ea86f029c9293d60c2991b9.
Zwei Testconsumer mit gemeinsamer transitiver Bibliothek verwerfen nach Änderung
deren alte Paketbelege; umbenannte Workspaces erzeugen identische semantische Bytes.
Historische P0-/w1-/w2-Fixtures bleiben erhalten. Notion-Importvorlage lokal unter
docs/notion/PKG1.md; kein Upload behauptet. GitHub-Abnahme/Merge folgt am PR.
Issue #16 bleibt eigener Tracker, obwohl Integrationsfixtures sein Szenario vorbereiten.
Zusätzlicher RED-Fall: zwei zulässige Quelldateien ergeben mehr als 128 KiB Core;
der Artefaktleser muss das Gesamtbudget verwenden. Getrennte Source-/Artefaktlimits
beheben den Fehler, ohne historische P0-Dateilimits zu verändern.

## 2026-09-20 — M1-Wiederverwendung und v0.5.0 Developer Preview (#16)

Eigenständiges Paket `remaining` ergänzt: während `app` den Minimumwert liefert,
berechnet der neue Verbraucher den zweiten Parameter minus diesen Minimumwert.
Beide importieren `rules`, welches dieselbe unabhängige `base`-Bibliothek nutzt.
Keine Compiler-/Runtime-/Opcodeänderung. Der identische Quellbaustein trägt zwei
unterschiedliche vollständige Programmverträge; er wird nicht durch ein bloßes
Umbenennen eines identischen Consumers simuliert.

TDD mit günstigen Workern: Demo-Abnahmetest zuerst bei fehlendem Script rot
(Exit 2), danach grün. CLI-Tests prüfen unterschiedliche Resultate 3/4 für 3,7;
die Demo prüft 3/0 für 7,3. Transitive Tests prüfen beide alten Paketbelege nach
semantisch äquivalenter Bibliotheksänderung gegen neue autorisierte Snapshots.
Alte Locks scheitern mit P_HASH, alte Belege gegen neu gelinkte Quellen mit
P_BINDING; beide neu erzeugten Gesamtbelege werden akzeptiert. Keine modulare
Beweiswiederverwendung behauptet: M1 prüft jedes vollständige Programm erneut.

Die Demo nutzt temporäre Kopien, neue exklusive Ausgabepfade pro Durchgang und
den aufrufenden Python-Interpreter. Review/Integration deckten Wiederverwendung
eines Ausgabepfads und zunächst nur einseitige Änderungsprüfung auf; beides ist
vor Abnahme korrigiert. Die Gesamtsuite verweigerte eine Änderung der eingefrorenen
historischen Assurance-Datei; sie blieb unverändert, der neue TCB-Vertrag liegt
separat unter docs/PKG1-ASSURANCE.md. Keine Baseline-Hashes angepasst.

Lokal 419 Tests bestanden, Ruff und striktes Mypy (27 Quelldateien) sauber.
Wheel 0.5.0 in frische virtuelle Umgebung installiert, tatsächlichen Import aus
site-packages nachgewiesen, beide Consumer über CLI geprüft/ausgeführt sowie
w2-Webkompilierung und Integritätsprüfung ausgeführt. Paketversion 0.5.0 und
unveränderte Webgenerator-Identität web.0.4.0 bewusst getrennt. Historisches
RELEASE.json bleibt als v0.2.0-Beleg erhalten. Release-Gates: unabhängiger
Programmiersprachenreview, grüne PR/main-CI, erst dann Tag und Developer Preview.

Unabhängiger Abschlussreview: keine offenen fachlichen Release-Blocker.
Reviewer prüfte zusätzlich gemischte Int/Bool-Parameter, let-Binder, importierte
und lokale Vorgängeraufrufe sowie die Ablehnung einer manipulierten Call-Zuordnung.
Bericht unter docs/reviews/M1-REVIEW.md; ausdrücklich KI-Fachreview, keine reale
akademische Begutachtung oder formale Verifikation der Python-TCB.

## 2026-09-20 — Ein Arbeitspaket, ein Merge, ein Release (#30)

Auf Nutzerwunsch keine Einzelissue-Merges mehr: gemeinsamer milestone-Branch,
vollständige Abnahme aller eingefrorenen Issues, ein Abschluss-PR, ein Release.
Vorhandene Issues GitHub-Meilensteinen M0–M6 und F1–F4 zugeordnet; M0/M1 sind
historisch abgeschlossen. Neue offene Issues #30–#37 ergänzen Prozess, integrierte
Sprach-/Webabnahme, CRM, Buchung, Shop-Challenge, begrenzte Live-Orchestrierung
und überprüfbare Token-/Zeitmetriken. Epics bleiben außerhalb einzelner Releases.

M2-Scope in release-plan.json: #17 #18 #19 #20 #30 #31, Ziel v0.6.0,
ready=false. Pyproject und veröffentlichte README-Version bleiben 0.5.0.
Diese Prozessänderung bleibt auf milestone/m2; kein vorbereitender Merge nach main
und kein zusätzliches Release. README/CHANGELOG/Release Notes werden zukünftig
im finalen Paket aktualisiert, nicht über spätere Direktpushes.

Live-Mergegate prüft exakte Issue-Menge, completed statt not_planned, Version,
Dokumentation und unabhängigen Reviewmarker. Branchschutz auf GitHub aktiviert
und zurückgelesen: aktueller PR, beide Python-Matrixchecks plus milestone-complete,
gebunden an GitHub Actions, auch für Admins; kein Force-Push/Löschen.
Die Automation liegt zunächst nur auf dem Arbeitsbranch; main erhält sie mit M2.

TDD: fehlender Publisher zuerst Importfehler, danach gemockte GitHub-Lebenszyklen.
Unabhängiger Review fand Draft-Discovery per ungeeignetem By-tag-Endpunkt und
Assetprüfung erst nach Veröffentlichung. Negativtests zuerst rot reproduziert;
authentifizierte paginierte Draft-Suche und Asset-/Zielprüfung vor Veröffentlichung
beheben beide Fehler. Reviews verlangen exakte Freigabezeile, normale Markdown-
Versionsüberschriften bleiben erlaubt. API-/Netzwerkfehler geben nichts frei.
Veröffentlichte Assets/Tags werden nicht überschrieben; nur private Drafts sind
wiederaufnehmbar. Milestone wird erst nach verifiziertem Release geschlossen.

Lokal 460 Tests bestanden, Ruff/Mypy (27 Quelldateien) sauber. Actionlint inklusive
Shellprüfung erfolgreich. 41 fokussierte Gate-/Publisher-Tests. Reale read-only
Prüfung gegen GitHub lehnt M2 korrekt ab (sechs offene Issues, ready=false und
fehlende finale Releaseunterlagen). Reale Veröffentlichung absichtlich nicht
ausgeführt. Unabhängiges Review unter docs/reviews/RELEASE-WORKFLOW-REVIEW.md
bestätigt Arbeitsbranch-Reife, ausdrücklich keine M2-Releasefreigabe.

Zusätzliche vier RED/GREEN-Fälle verhindern einen zweiten Abschluss-PR für einen
bereits geschlossenen Meilenstein oder eine bereits veröffentlichte/getaggte
Version. Main-Veröffentlichungswiederholungen bleiben separat idempotent möglich.
Zwei Builds mit fixiertem Backend und gleichem Commitzeitstempel sind bytegleich;
frische Wheel-Installation besteht pkg1-Demo und w2-Buildintegritätsprüfung.

## 2026-09-20 — M2 strukturierte A1-Sprache (#17–#20, #31)

Sechs normative Verträge frieren Typen, Generics, kanonische IR, versionierte
Checkerregeln, bounded Collections/Text und die integrierte Abnahme ein. A1 ist
additiv; P0/w1/w2/pkg1 bleiben unverändert. Die IR nutzt immutable SSA-Werte,
explizite Effekte/Orte und kanonisches JSON/Hashing. Callgraph und statische
Callbacks sind geschlossen und azyklisch; Generics werden nur für erreichbare
Instanzen deterministisch und budgetiert spezialisiert.

TDD mit drei günstigen Workern: nominale Records/Varianten/Option/Result,
Collections/Text sowie Generics/Nat wurden in getrennten Dateien mit RED-Fällen
begonnen. Die Integration ergänzt Referenzinterpreter, explizite Prüfregeln,
exakt rekonstruierte Zertifikate, stabile Diagnosen und einen eigenständigen
JavaScript-Targetemitter. Zwei fachlich verschiedene Consumer verwenden zwei
nominale Records und Kapazitäten; Unicode-Ergebnisse werden gegen Node.js
differential geprüft. Ausführung, struktureller Beweis und Targetvergleich
bleiben drei getrennte Aussagen.

Lokale Zwischenabnahme nach adversarialer Review-Reparatur: 530 Tests, Ruff und
striktes Mypy grün. Der erste Review verweigerte die Freigabe wegen gemeinsamer
Zertifikatslogik, unvollständiger IR-Typprüfung, Schema-/Hashabweichung und
Target-Divergenzen. Unabhängige Evidenzrekonstruktion, vollständige statische
und Hostgrenzen-Prüfung, normativer Frame-Hash sowie fail-closed Text-/Integer-
Targetregeln beheben diese Befunde. Ein zweiter Re-Review fand vier weitere
Hostgrenzenlücken; die abschließende
Reparatur validiert auch Option/Result-Werte, unbekannte Nominaltypen,
Target-Eingaben und verpflichtende Parameter-/Resulttypen fail-closed.
Der dritte Re-Review ergänzte Callback-Elementtypen, korrekte verschachtelte
Variantauflösung, verpflichtende Const-Typen und exakt geschlossene Resultwerte.
Der vierte Durchgang schloss den letzten Wildcardpfad: `list_empty` verlangt
jetzt einen expliziten Elementtyp mit übereinstimmender Kapazität.
Vor Release folgen frische Wheel-Installation, GitHub-CI und unabhängiger
KI-Fachreview.


## 2026-10-08 — M3 implementation started (#21, #22, #32)

- Authorized scope: the full roadmap, delivered one milestone at a time; current
  work branch `milestone/m3`, release candidate remains `ready: false`.
- Four bounded GPT-6.1-Sol workers handle effect checking, wire codecs, typed SQL
  queries and the additive A1 source frontend. Integration and independent review
  remain separate responsibilities. Existing W1/W2/pkg1 fixtures remain frozen.
- The workspace had no checkout. All 273 upstream blobs, the root tree and the
  signed upstream commit `853d7e73aec56fa37325833b3ec1a0394cc2d0a4` were
  reconstructed through the GitHub connector and verified by Git object hashes.
  Local history is a shallow checkout at that original commit.
- Python 3.13 environment created. Locked dependency installation is blocked by
  DNS/network access; pytest, Ruff, Mypy and Z3 are unavailable locally. Isolated
  stdlib unittest behavior checks do not replace the mandated full acceptance.
- TDD regression: canonical JSON sorting changed record_make field dictionary
  order and caused valid nonalphabetical record declarations to fail validation.
  RED: one canonical roundtrip error, two other checks passed. GREEN: compare
  the exact field-name set (as the existing type checker already does), preserving
  nominal identities, field types and ordered declarations in the semantic hash.
  All three `test_a1_canonical_record.py` tests now pass on Python 3.13.
- No release, completion claim or issue closure. Real D1/browser evidence and
  the full matrix remain required before M3 acceptance.

- Remote GitHub Actions remains available despite local DNS failure. Checkpoint
  `a25c74daaba21731bf0cb9298332e6014f634965` passed the full Python 3.12/3.13
  matrix: 533 pytest tests (plus 3 subtests), Ruff and strict Mypy. This evidence
  covers that checkpoint only, not later uncommitted M3 implementation.
- Second TDD regression: normative primitive string type spellings on const
  instructions raised AttributeError in the interpreter. RED: 4 subtest errors;
  GREEN after guarding the text-object branch: 2 tests, all 12 primitive and
  invalid-literal subcases pass. The formal type contract is unchanged.
- Integrated the README proposal from PR #39 head
  `923273a8d776eb442d13b4008138d2901a6edfab` into M3, qualifying independent
  checking to supported calculation profiles, correcting the released-version
  marker and repository URLs, and pointing the setup checkout at v0.6.0.
  PR #39 remains open until package integration is accepted; no separate main merge.

- Foundation checkpoint `4ad2113ecff5e470d4f09badd77ad29bcdcf7493` passed
  585 pytest tests plus 150 subtests in CI; Ruff found two style/default issues,
  fixed before the next checkpoint. Mypy was not reached in that run.
- Added general typed program validation, canonical web/UI-library sources,
  server/client emitters and source-bound builds. Both example sources consume
  the same UI library; no history/planner-specific compiler branches were added.
- TDD compiler and CLI: missing-module/entrypoint RED, then deterministic build,
  modified-library invalidation, artifact tamper rejection and no-clobber CLI GREEN.
  Added strict generated TypeScript checks to CI; these are not browser/host evidence.
- Independent AI foundation review found and verified repairs for deep source
  literal validation, immutable source/hash pairing and cross-runtime depth errors.
  Second integration review additionally found oversized legal wire responses and
  unresolved selection references in unused components; repairs are in progress.
- Real target acceptance remains blocked by the unavailable local pinned host and
  restricted network/browser environment. This does not authorize issue closure,
  M3 release, or beginning later milestone releases. Full scope stays open.

- Integration review repairs completed: static wire byte/node budgets include
  worst-case escaping and the request envelope; unused component selections are
  checked; current eight-row examples compile and recompute exactly. Independent
  AI recheck reproduced rejection of both original counterexamples and the
  5,361-node/byte-fitting edge case. This is progress review, not release approval.
- Third core TDD regression: 1,200 shallow function declarations with a terminal
  entry failed due recursive static DFS. RED: three errors; iterative DFS preserves
  deterministic cycle rejection while allowing the declared graph. GREEN: three
  tests cover valid shallow execution, cycle rejection and the unchanged runtime
  call-depth limit. No Python recursion-limit tuning or budget bypass.

- Checkpoint `4779faa3e398df72b71b7acec4d890fd50a37e14`: full pytest
  638 tests plus 176 subtests and Ruff passed; both generated examples passed
  strict TypeScript 5.9.3 with React 19.2.2 types. Mypy identified 14 variable
  reuse/narrowing errors in four new files. These were fixed without suppressions
  or relaxed strictness; focused effects/program/source/build tests remain green.
  The next exact checkpoint must pass the full matrix before calling this code
  baseline verified. M3 scope/release acceptance remains independently incomplete.

- Verified exact implementation checkpoint
  `3bc7b319565644dff577cae96b20dcc4ac971968`: GitHub Actions run
  https://github.com/ShadowsInThe-Space/llm-language-mvp/actions/runs/37800192253
  succeeded on Python 3.12 and 3.13. Each matrix job passed 638 tests plus
  176 subtests, Ruff and strict Mypy (50 source files). The Python 3.13 job also
  passed strict generated-target TypeScript for both history and tasks.
- This is a verified implementation checkpoint, not M3 completion. Outstanding
  executable pure-library integration, pinned host, actual D1/browser and final
  wheel/release acceptance are tracked in docs/GENERAL-WEB-PREVIEW.md.
  No issue was closed, final PR created, main merged or release published.
- Resource counters for aggregate tokens, wall-time tokens/s and complete elapsed
  session duration are unavailable; no worker token counts are estimated.

### 2026-10-08 — M3 executable pure libraries, continuation

- Continued with six bounded GPT-6.1-Sol workers, including an independent read-only
  AI reviewer. Added exact typed parameter transforms to existing query actions;
  all arguments read original decoded inputs and replacements apply together.
  Authorization precedes execution, and SQL binding checks follow transformation.
- Added an independent portable A1 runtime with explicit exported-entry whitelist,
  strict native-value monitors, safe integers, Unicode checks and capped resource
  budgets. The historical Node target and frozen core format remain unchanged.
  General program admission and runtime emission share the portable validator.
- Both history and task sources execute the same title-preview library. Generated
  server runtime, source snapshot and runtime identity are manifest-bound. Client
  output remains byte-identical when only the server helper body changes.
- Review reproduced shallow nominal literal admission and unsafe target literals;
  new regressions require static rejection before executable program admission.
  The compiler still permits unused libraries as explicitly non-executed provenance.
- Client review found SSR controls usable before hydration. Added disabled readiness
  gates and an actual React SSR/jsdom hydration regression, including StrictMode.
- Checkpoint `2132f35be5de295f4addd798cd87685cb8b6697c` ran full CI: both Python
  versions passed 662 tests plus 203 subtests with one optional React test skipped
  in the baseline run; strict Mypy passed 51 source files. The separately provisioned
  React job passed all five tests, and isolated installed-wheel compilation/binding
  passed for both applications. Ruff and generated TypeScript exposed remaining
  formatting/type errors; this checkpoint is not declared fully green.
- Real Node SQLite end-to-end tests execute source, pure transformation, emitted
  SQL, codec and response paths for both examples, including CAS conflict and
  database close/reopen. This is SQLite evidence, not Cloudflare D1 acceptance.
- Remaining package acceptance still includes the pinned external Vinext host,
  actual D1/browser runs, built client/source-map inspection and final release
  review. No issue closure, main merge or release is authorized by these checks.
- Independent AI recheck found no open blocker in the bounded pure-transform
  slice. Final focused runs passed 91 general-web tests (one local React skip)
  and 15 portable-runtime tests. Added actual callback reachability, nested
  structured boundaries, fresh collection budgets and aggregate text-work checks.
- Checkpoint `f3fddd56c466ca8318a4dde5607c34ea822b348a`, Actions run
  https://github.com/ShadowsInThe-Space/llm-language-mvp/actions/runs/37813625006:
  Python 3.12 and 3.13 each passed 672 tests plus 208 subtests; one optional
  React test was skipped in the baseline and all five passed in the dedicated
  provisioned React run. Strict Mypy passed 51 source files; both generated
  applications passed strict TypeScript and installed-wheel checks. Ruff alone
  found an unbound-loop-variable warning and one 102-character test line.
  Bound the per-function inference environment explicitly and wrapped that line;
  the 15 portable-runtime tests still pass. Full CI reruns on the repair commit.
- Verified repair checkpoint `90d993d2008c7f900ce01fb95fd78bd6bffebfa6`:
  https://github.com/ShadowsInThe-Space/llm-language-mvp/actions/runs/37814005914
  is fully green on Python 3.12 and 3.13: 672 tests plus 208 subtests per version,
  Ruff and strict Mypy (51 source files). Strict generated TypeScript passed for
  both examples. The dedicated React SSR/jsdom hydration run passed all five tests
  without the baseline's optional-toolchain skip. Both installed-wheel checks
  passed. The follow-up changes only the evidence documentation.

### 2026-10-09 — M3 host acceptance and history behavior correction

- The remaining host environment was not an external authorization blocker.
  Added a pinned Vinext 1.0.0-beta.5/Vite 8.0.13/React 19.2.6 fixture using
  official Cloudflare plugin 1.31.0 and Wrangler 4.80.0, built workerd output,
  local D1 bindings and Chromium/Firefox/WebKit acceptance. No generated target
  file is hand-patched. The local shell cannot resolve package hosts; CI owns
  dependency installation and execution. This does not require a cloud deployment.
- Initial host checkpoint `0e1c091f9842fb8b7f944f32244cfd7be2355db4` built
  successfully and passed client/source-map inspection (10 JS files, seven maps).
  The actual D1 run exposed a non-JSON response from the Tasks route. Added host
  diagnostics; no D1/browser acceptance is claimed from this failing run.
- Acceptance review also found previously overlooked functional gaps: the example
  truncated stored text, had no multiline control, and hid records beyond the
  first page. Corrected both examples to preserve admitted 4096-byte UTF-8 text,
  including empty and multiline input. The shared A1 helper is intentionally
  neutral; nonidentity transforms remain covered by dedicated runtime tests.
- Added generic closed keyset cursors with lexicographic ordering and a primary-key
  tie breaker, checked continuation-action contracts, textarea controls and visible
  successful-request counters without introducing an unmodeled clock effect.
  One-row example pages retain the exact existing 32768-byte wire bound.
- Independent review reproduced D1's 100-binding limit with a 107-binding query;
  compilation now rejects excess binding/SQL-byte budgets. Previous-page memory
  is bounded while forward paging remains available. Review also closed inline
  source-map audit and false-positive process-restart evidence gaps with regressions.
- Focused general tests passed locally; full exact-snapshot CI, pinned lockfile,
  genuine local D1 and browser evidence still gate completion. M4 tenant, session,
  general idempotency, transaction and migration work is not pulled into M3.

### 2026-10-09 — Real target evidence and remaining host lifecycle failure

- Checkpoint `3c740ebb8a231255aa6afb0cb4b8931e0980a09e`, Actions run
  `37977221372`, passed 703 tests and 260 subtests on each Python version,
  Ruff, strict Mypy, generated TypeScript, six dedicated React tests and both
  isolated-wheel examples. The pinned host built and its ten client scripts and
  seven source maps passed the static bundle audit.
- Actual local D1 passed concurrent revision updates with exactly one winner,
  rejected writes, and read-only persistence checks after a verified stopped
  process and restart. All 24 browser interaction cases passed across Chromium,
  Firefox and WebKit; one of nine API cases received a transient HTTP 503.
  Thus 32/33 was partial acceptance, not a release pass.
- Committed the exact CI-produced npm lockfile in `6a868f9`, then removed
  bootstrap dependency resolution. Run `37977968445` passed the real local D1
  conditional INSERT SELECT probe but reproduced the HTTP 503 during seed checks.
  Its body identifies the pinned Wrangler proxy's worker-restart path; the
  generated dispatcher does not produce that response. Host lifecycle repair is
  required; no write retries or softened assertions hide the failure.
- Review strengthened the conditional-insert probe: replay rejection must occur
  with policy enabled and capacity remaining, so capacity cannot mask a missing
  replay predicate. SQLite mutation discrimination passes; actual D1 must rerun.
- Candidate version/docs are prepared but remain explicitly unpublished and
  unapproved. The existing PR #39 landing-page improvements are already absorbed;
  stale version links, P0-only assurance wording and audit limitations are
  reconciled on this one milestone branch rather than merging an obsolete README.

### 2026-10-09 — Correcting the host diagnosis without weakening acceptance

- The candidate documentation edit accidentally touched frozen `docs/ASSURANCE.md`.
  The regression caught its digest drift; restored its exact original bytes and
  moved current profile context to the additive M3 guide. All 55 historical raw
  hashes match without editing the baseline fixture or expected hashes.
- `cb7f3bce1e13b0c0d2d3898cc087671511cac328` / run `37979355263`
  restores the full green Python/type/wheel matrix. The strengthened actual D1
  INSERT SELECT probe passed counts `[1,0,0,0,1,0]`, including replay rejection
  with one free slot. The subsequent seed still received HTTP 503 after an
  early rejected request, so the milestone remains unapproved.
- Pinned Wrangler source inspection corrected the initial restart diagnosis:
  its proxy compares a request-path URL with a root URL when classifying errors.
  Therefore ordinary transport failures can receive its misleading restart text
  even when the worker is unchanged. Startup custom-build log lines are not proof
  of a later reload. The speculative custom watcher was removed entirely.
- The concrete remaining hypothesis is unread request bodies on early rejection.
  The server fix uses the existing bounded reader to consume small rejected
  bodies without decoding or authorization/database work, preserving the original
  rejection status and byte/time limits. Overflow/timeout cancellation must never
  introduce an unbounded wait. The existing real-target rejected-request/following-
  read sequence remains the integration regression, with no request retries.

### 2026-10-09 — Complete M3 technical acceptance

- Bounded rejected-body disposal passed its three RED-to-GREEN stream regressions
  and all 17 dispatcher tests. The unchanged real D1 rejection/following-read
  sequence now passes under the original pinned Wrangler host. The speculative
  custom watcher helpers are deleted; neither target dependencies nor generated
  application artifacts were patched, and no request retry was introduced.
- Exact code checkpoint `6b8d4a09f03001f09cea9c4bdf3f0de928a849c3`, Actions
  https://github.com/ShadowsInThe-Space/llm-language-mvp/actions/runs/37980399274,
  passed every job: 706 pytest tests and 260 subtests on each Python 3.12/3.13,
  Ruff, strict Mypy on 51 source files, both generated TypeScript targets, all six
  provisioned React tests and both isolated-wheel examples. The baseline's one
  optional React skip is covered by that separately provisioned six-test run.
- Built Vinext acceptance passed all 33 Chromium/Firefox/WebKit browser/API cases
  without retries in 47 seconds. The client audit passed ten JavaScript files and
  seven external source maps. Both host settings tests and the committed lock gate
  passed. Actual local D1 verified conditional INSERT SELECT mutation counts
  `[1,0,0,0,1,0]` with spare replay capacity, 26 seed requests including one CAS
  winner, and five persisted-value reads after the old process/listener stopped.
- An independent AI specialist independently fetched these exact job logs and
  found no remaining implementation blocker. Final documentation and the review
  attestation are prepared on the work branch. Issue evidence, the exact final
  candidate gate, one package PR and main-SHA release validation remain the normal
  delivery sequence; passing local-provider tests is not a cloud deployment claim.
- The separate reviewer approved the final source/document scope in
  `docs/reviews/M3-REVIEW.md` after independently reading the complete green logs
  and final documentation changes. Readiness is now enabled for the complete
  unchanged issue set #21/#22/#32. It authorizes the candidate delivery gates,
  not an unvalidated main merge or publication.

## 2026-12-12 — Research-driven Factory priority and pre-implementation decisions (#51)

**Status:** roadmap and F1 work-branch preparation only. Owner authorized the
research-driven re-prioritization after a simulated three-perspective AI review.
That discussion was not independent academic review. The previous released
main is `66cdb5182eb15bf51f8deda3805cb1769e766078` (v0.7.0, M3).
Release and successful historical CI were inspected; no new tests, live
provider run, benchmark, implementation or release acceptance occurred.

**Decision:** treat the LLM-native efficiency claim as a falsifiable hypothesis,
not an established property. Preserve P0/A1/web normative semantics and the
existing independent certificate checker. Z3 provides search candidates;
a solver verdict alone does not authorize P0 release. Explicitly separate
source/IR assurance, translation, target execution, and intent validation.

**Delivery and scope:** F1 then F2 before M4, with one active release scope.
Add existing unassigned #44/#45/#46 to F1 (contract inventory, revision evidence,
replayed counterexamples/multi-module drift); add #48 to F2 (paired benchmark).
Actual F1 issue set is [1,2,7,36,44,45,46]; actual F2 is [4,8,9,37,48].
No previous completed or frozen scope is reduced. Prepare milestone/f1
with `ready: false`, target v0.7.1 prerelease, retaining reserved M4 v0.8.0.
Version choice is an interim 0.x research preview, not a patch compatibility
promise; proposed F2 v0.7.2 is not yet frozen. All issues remain open until
acceptance, and independent scope/release review remains required.

**Runtime architecture:** reuse run_factory and CandidateProvider. Start with
two proposal responsibilities (specification/challenge and implementation/repair)
and a deterministic independent acceptance responsibility; other agent roles
are on-demand invocations, not permanently running processes. Authorization,
capability and budget enforcement live outside model control. Validate
specification consistency and examples before freezing, but do not claim to
prove human intent. Keep #52 DO NOT DO YET for general reasoning plug-ins.
No proof cache or new persistent store for the first repair loop. Counterexamples
must satisfy the actual obligation assumptions and be independently replayed.
Full final project verification remains required; no acceptance on unknown,
timeout, unsupported theory or missing evidence.

**Research:** #48 defines a matched P0/Dafny synthesis baseline; #63 grammar
masking, #64 bounded deterministic repair and #55 quantized workers are
conditional isolated follow-ups. See docs/research/LNV-BENCH-v1.md.
Measure all sessions, including failures; pin model/tokenizer/backend/tasks/
specs/limits and publish negative results. No fine-tuning, routing switch,
probabilistic truth gate or new syntax to manufacture a benchmark win.
Primary-source anchors checked: arXiv:2509.22908; arXiv:2504.09246 and
DOI:10.1145/3729274; Alive2 DOI:10.1145/3453483.3454030. These are motivations,
not evidence for our own system. For new sources verify identity/version/date,
methods/assumptions, baseline and artifacts; reproduce before adoption.
Target translation validation via #26 only when justified; runtime checks
remain unless the applicable guarantee is actually established.

**Next execution:** independently review this scope, confirm local worktrees and
release base, run the exact baseline, then RED/GREEN/REFACTOR for #44/#45 and
the bounded harness. See #36/#46 for the offline then real authorized run.
Do not start a parallel release branch, change frozen fixtures or publish.
Token usage/throughput and elapsed-time metrics for this planning interaction
are unavailable; do not infer them.

## 2026-12-12 — Conditional GGUF repair experiment (#8, #48, #55)

[H5 in LNV-Bench](docs/research/LNV-BENCH-v1.md#71-local-gguf-repair-pilot-with-unsloth)
isolates a single repair adapter on a frozen quantized model. Pairing identical
failures removes changes in the starting candidate and precision as explanations
for a difference in repair success. Family-level separation limits leakage from
related repairs. Independent acceptance remains mandatory for each candidate.
The adapter can be removed without rewriting the base. F1 scope and the original
benchmark count remain unchanged.

Documentation checks covered the two-file diff, internal section reference,
unchanged baseline and pilot criteria. No training, hardware benchmark, compiler
test or routing change. Session token counts, throughput and duration unavailable.
