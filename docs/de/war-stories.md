# ⚔️ War Stories

🇬🇧 [English](../war-stories.md) · 🇩🇪 Deutsch

Dinge, die beim Bau von OrderFlow kaputtgegangen sind oder die ich absichtlich kaputt gemacht habe, und was mir jedes
davon beigebracht hat. Neueste oben. Jeder `feat`/`fix`-Commit fügt hier einen Eintrag hinzu oder aktualisiert einen
(erzwungen durch `.githooks/commit-msg`).

Commit-Nachrichten, Fehlermeldungen und Befehle stehen im Original auf Englisch, so wie sie im Log erscheinen.

---

## Vorlage

```markdown
## #N — <kurzer, einprägsamer Titel> (JJJJ-MM-TT)

**Commit:** `<type(scope): message>`

**Symptom:** was ich gesehen habe (genauer Fehler / kubectl-Ausgabe), bevor ich irgendetwas verstanden hatte.

**Ursache:** warum es tatsächlich passiert ist.

**Fix:** was ich geändert habe, und wie ich es überprüft habe.

**Außerdem gelernt:** Nebenerkenntnisse, Stolperfallen, Befehle, die man sich merken sollte.

**Konzept:** die allgemeine Idee dahinter (DDIA / verteilte Systeme), in ein oder zwei Sätzen.
```

---

## #16 — Das Volume, das leer blieb (2026-11-26)

**Commit:** `feat(infra): run Kafka locally in KRaft mode with persistent storage`

**Symptom:** Ich habe Kafka mit einem Named Volume zu `docker-compose.yml` hinzugefügt. In meiner ersten Konfiguration
waren die Listener falsch, und als es endlich startete und `(healthy)` anzeigte, sah alles fertig aus. Aber
`ls /var/lib/kafka/data` im Container war **leer**. Kafka schrieb nach `/tmp/kafka-logs` im Container, also hätte
jedes `--force-recreate` alle Topics und Nachrichten gelöscht.

**Ursache:** zwei getrennte Fehler, beide unsichtbar, solange alles auf einer Maschine lief.
1. **Das Volume:** Ein Volume zu mounten legt nur einen Ordner an. Es sagt dem Programm nicht, dass es ihn benutzen
   soll. Sobald man irgendeine `KAFKA_*`-Umgebungsvariable setzt, verwirft das `apache/kafka`-Image seine Standardwerte,
   und `log.dirs` fällt auf `/tmp/kafka-logs` zurück.
2. **Die Listener:** Mein erster Versuch hat `localhost` für den internen Listener und `0.0.0.0` für den externen
   angekündigt. `ADVERTISED_LISTENERS` ist die Adresse, die Kafka den *Clients zum Verbinden mitteilt*. `localhost` im
   App-Container ist der App-Container selbst (dieselbe Lektion wie #1), und auf `0.0.0.0` kann man lauschen, sich
   aber nicht damit verbinden.

**Fix:**
- `KAFKA_LOG_DIRS: /var/lib/kafka/data`, damit die Daten im Volume landen.
- Drei benannte Listener: `INTERNAL://kafka:29092` (Container), `EXTERNAL://localhost:9092` (mein Laptop),
  `CONTROLLER` auf 9093 (wird nie angekündigt, Clients sprechen nicht mit ihm).
- Nur `9092` wird veröffentlicht. `29092` ist Container-zu-Container, und `9093` ist intern für Kafka.
- Veröffentlichte Ports sind an `127.0.0.1` gebunden (Kafka und Postgres). Kafkas Listener hat keine
  Authentifizierung, also hätte in einem geteilten Netzwerk jeder jedes Topic lesen oder beschreiben können (im
  PR-Review gefunden).
- `KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"`, damit ein Tippfehler im Topic-Namen laut fehlschlägt, statt ein neues
  Topic anzulegen.
- Ein Healthcheck, und `app` wartet auf `service_healthy`.

Überprüft: ein Topic `persist-check` angelegt, `docker compose up -d --force-recreate kafka` ausgeführt, und das Topic
war danach immer noch aufgelistet.

**Außerdem gelernt:**
- `LISTENERS` = wo Kafka lauscht (`0.0.0.0` ist in Ordnung). `ADVERTISED_LISTENERS` = was es den Clients mitteilt (muss
  ein erreichbarer Name sein).
- Docker liest `docker-compose.yml` nur, wenn es den Container **erstellt**. Nach einer Änderung `--force-recreate`,
  sonst testet man die alte Konfiguration. Das ist mir zweimal passiert.
- Die Warnungen `Connection to node -1 could not be established` direkt nach einem Neustart bedeuten, dass Kafka noch
  hochfährt. Der Client versucht es erneut. Genau dafür ist der Healthcheck da.
- Leerzeichen in Kommalisten: Manche Kafka-Einstellungen entfernen sie, manche nicht. `a,b,c` schreiben.

**Konzept:** „Es läuft" ist nicht „es funktioniert". Ein gesunder Container beweist, dass der Prozess läuft, nicht dass
die Daten dauerhaft gespeichert sind oder dass andere Container ihn erreichen können. Teste die Eigenschaft, die du
brauchst (Daten überleben einen Neustart), nicht das Symptom, das du siehst (grüner Status).

## #15 — Zwei Stornierungen, beide 200 (2026-11-25)

**Commits:**
- `feat(order): track order status, starting as CREATED`
- `feat(order): let clients cancel orders, rejecting repeat cancels with 409`
- `feat(order): reject concurrent updates to the same order with 409`
- `fix(order): only allow cancelling orders that are still CREATED` (nach dem PR-Review)
- `refactor(order): build the cancel response from the saved order` (nach dem PR-Review)
- `fix(order): make repeat cancels return 200 instead of 409` (nach dem PR-Review)
- `fix(order): remove DELETE /orders/{id}, orders are cancelled, never deleted` (nach dem PR-Review)

**Symptom:** Eine Bestellung hatte keinen Lebenszyklus, also konnte ein Client sie nicht stornieren. Die erste Version
von `cancel()` hatte außerdem ein verstecktes Problem. Zwei Requests, die dieselbe Bestellung gleichzeitig lesen,
bestehen beide die Prüfung und speichern beide, und das letzte Speichern überschreibt still das erste. Heute heißt
das: zwei Stornierungen, beide `200`. Sobald Payment Bestellungen bestätigt (Phase 2), wird es schlimmer: Ein Kunde
storniert, dann speichert der Zahlungsablauf seine alte Kopie als `CONFIRMED`. Die Bestellung wird verschickt,
nachdem sie storniert wurde.

**Ursache:** Die Regel in `Order.cancel()` prüft den Status **im Speicher**. Jeder Request lädt seine eigene Kopie der
Zeile, und keine Kopie weiß, dass die andere existiert. Ohne Version prüft das `UPDATE` nicht, ob sich die Zeile seit
dem Lesen geändert hat. Es schreibt einfach.

**Fix:**
1. Migration `V3` + Enum `OrderStatus` (`CREATED`, `CONFIRMED`, `CANCELLED`), gespeichert als `STRING`, mit einem
   `CHECK`-Constraint.
2. `POST /orders/{id}/cancel`: Die Regel lebt in `Order.cancel()` (kein Setter für `status`). Nur eine
   `CREATED`-Bestellung kann storniert werden. Eine wiederholte Stornierung gibt `200` zurück (idempotent),
   `CONFIRMED` gibt `409` zurück, und eine unbekannte ID gibt `404` zurück.
3. Migration `V4` + `@Version` auf `Order`. Hibernate schreibt jetzt `UPDATE ... WHERE id = ? AND version = ?`. Hat
   jemand anderes zuerst gespeichert, passt die Version nicht mehr, 0 Zeilen werden aktualisiert, und das Speichern
   wirft `ObjectOptimisticLockingFailureException`, die der Handler in `409` umwandelt.
4. `DELETE /orders/{id}` entfernt. Damit konnte man eine `CONFIRMED`-Bestellung hart löschen und die
   Stornierungsregel umgehen.

**Was das PR-Review geändert hat:** Meine erste Version erlaubte das Stornieren einer `CONFIRMED`-Bestellung und gab
`409` für eine wiederholte Stornierung zurück. Beides war falsch. An einer `CONFIRMED`-Bestellung hängt eine Zahlung,
und noch kann nichts sie freigeben oder erstatten, also bleibt sie bis Phase 2 gesperrt. Eine wiederholte Stornierung
ist meistens ein Client, der es nach einer verlorenen Antwort nochmal versucht: Die Bestellung *ist* storniert, also
ist die ehrliche Antwort `200`, nicht „deine Stornierung ist fehlgeschlagen".

Überprüft mit curl (Stornieren → `200`, unbekannt → `404`), einem Unit-Test für die Regel (`OrderTest`) und einem IT,
der zwei Kopien derselben Bestellung lädt, die erste speichert und erwartet, dass das Speichern der zweiten
fehlschlägt. Ich habe diesen IT ohne `@Version` scheitern sehen („nothing was thrown"), bevor ich ihn grün gemacht habe.

**Außerdem gelernt:**
- `git branch -m feat/order-status` **benennt den aktuellen Branch um**, und ich war auf `main`. `git checkout -b`
  legt einen neuen an.
- `EnumType.ORDINAL` speichert 0/1/2. Eine Umsortierung des Enums ändert still die Bedeutung jeder Zeile, also
  `STRING` verwenden.
- Ein DB-`DEFAULT` reicht nicht: Hibernate fügt ein explizites `NULL` ein, wenn das Java-Feld nicht initialisiert ist.
- `ALREADY_REPORTED` ist `208`, ein **Erfolgs**code. „Das geht gerade nicht" ist `409 CONFLICT`.
- Nie eine bereits ausgeführte Migration ändern (Checksum-Fehler, siehe #12). Eine Änderung kommt in die nächste Version.
- Ein fehlschlagender Unit-Test stoppt den Build, bevor Failsafe die ITs ausführt, also kann „ITs bestanden" bedeuten
  „ITs sind nie gelaufen".
- In `assertThrows` hatte ich zuerst die falsche Exception eingetragen. Der Test schlug mit der *echten* Exception
  fehl, und das hat gezeigt, dass `@Version` funktioniert.
- Eine Operation, die wiederholt werden kann, sollte **idempotent** sein: Sie zweimal auszuführen ergibt dasselbe
  Ergebnis wie einmal. Oft reicht der Zustand allein, ohne Idempotency Key: „schon `CANCELLED`" heißt „erledigt",
  also `200` zurückgeben.
- Keinen Endpoint „für später" behalten, wenn er eine Regel umgeht. Bestellungen sind Datensätze: Sie werden
  storniert, nie gelöscht.

**Konzept:** Optimistic Concurrency Control. Die Zeile beim Lesen nicht sperren. Stattdessen beim Schreiben prüfen,
dass niemand sie seit dem Lesen geändert hat (Compare-and-Set auf eine Versionsnummer). Eine Prüfung, die nur im
Speicher lebt, kann andere Requests nicht sehen. Das Schreiben selbst muss die Bedingung mitbringen (DDIA Kap. 7,
Lost Updates verhindern).

## #14 — Fehler des Clients gaben 500 zurück (2026-11-23)

**Commits:**
- `fix(order): return 400 with field errors instead of 500 for invalid orders`
- `fix(order): return field errors for non-numeric values and oversized input` (nach dem PR-Review)
- `fix(order): never return 500 from the error handler for an empty JSON path` (zweites Review)
- `fix(order): reject decimal quantities instead of silently truncating them` (drittes Review)
- `fix(order): reject zero-price orders and say when quantity must be a whole number` (viertes Review)

**Symptom:** Ich habe absichtlich `POST /orders` mit ungültigen Eingaben geschickt:

| Request | Antwort |
|---|---|
| kein `quantity` | `500 Internal Server Error` |
| `"quantity": -5` | `500 Internal Server Error` |
| kein `customerName` | `500 Internal Server Error` |
| `"price": "abc"` | `400 Bad Request`, aber der Body sagte nicht, welches Feld falsch war |

Alle vier sind Fehler des Clients, sollten also `4xx` sein. Ein `500` sagt dem Client „der Server ist kaputt", und
ein Entwickler, der meine API benutzt, hatte keine Möglichkeit zu wissen, was er korrigieren muss.

**Ursache:** Nichts hat den Request geprüft, bevor er den Code erreichte, und nichts hat die Exceptions danach
behandelt. Jeder ungültige Request ist an einer anderen Stelle abgestürzt:
- **Kein quantity:** Jackson hat `quantity` auf `null` gesetzt. Der Mapper hat es an `setQuantity(int)` übergeben,
  und Java kann `null` nicht in einen `int` unboxen, also flog eine `NullPointerException`.
- **Negatives quantity:** Der Java-Code hat `-5` akzeptiert. Erst Postgres hat es mit dem `CHECK`-Constraint gestoppt.
- **Kein customerName:** dasselbe. Postgres hat es mit `NOT NULL` gestoppt.
- **price "abc":** Jackson konnte es nicht parsen. Spring macht daraus automatisch ein `400`, aber mit einem
  generischen Body.

Spring Boot beantwortet jede nicht behandelte Exception mit `500`, auch wenn die eigentliche Ursache eine ungültige
Eingabe ist.

**Fix:** die Anfrage an der Tür validieren und einen klaren Fehler-Body zurückgeben:
- `spring-boot-starter-validation` hinzugefügt (ohne `<version>`; der Spring-Boot-Parent verwaltet sie).
- Constraints auf `CreateOrderRequest` gesetzt: `@NotBlank` auf die Strings, `@NotNull @Positive` auf `quantity` und
  `@NotNull @DecimalMin("0")` auf `price`.
- `@Valid` am `@RequestBody` in `OrderController` hinzugefügt, damit ungültige Eingaben abgelehnt werden, bevor
  irgendein Code von mir läuft.
- `spring.mvc.problemdetails.enabled=true` aktiviert, damit Fehler das Standardformat RFC 9457 nutzen
  (`application/problem+json`).
- `ApiExceptionHandler` (`@RestControllerAdvice`) fügt diesem ProblemDetail eine `errors`-Map hinzu (Feld → Meldung).

Ich habe es mit curl und zwei Integrationstests überprüft: einer mit fehlendem Feld und einer mit lauter ungültigen
Feldern (4 Fehler). Ich habe `@Valid` einmal entfernt, um einen Test scheitern zu sehen: Er stürzte mit derselben
`NullPointerException` ab, also aus dem richtigen Grund. Dann habe ich es wieder eingefügt, und die Tests waren grün.

Das PR-Review (#10) hat zwei Lücken gefunden, die ich in einem zweiten Commit behoben habe:
- **`"price": "abc"` hatte immer noch einen generischen Body.** Die Validierung läuft hier nie, weil Jackson
  fehlschlägt, bevor das Record existiert. Ich habe `handleHttpMessageNotReadable` überschrieben: Ist die Ursache
  Jacksons `InvalidFormatException`, liefert `getPath().get(0).getPropertyName()` das Feld, und die Antwort sagt
  `"price": "must be a valid number"`. Kaputtes JSON (kein Feld, das man nennen könnte) gibt weiterhin ein sauberes `400`.
- **Eingaben, die größer als die DB-Spalten waren, gaben immer noch ein `500`.** `@Size(max = 255)` auf den Strings
  (`VARCHAR(255)`) und `@Digits(integer = 10, fraction = 2)` auf `price` hinzugefügt.

Das zweite Review hat zwei weitere Dinge gefunden:
- `getPath().get(0)` konnte bei einem leeren Pfad werfen, und eine Exception *im* Error-Handler ist wieder ein `500`.
  `!ife.getPath().isEmpty()` zum `if` hinzugefügt.
- Ich hatte außerdem `@Max(1000)` auf `quantity` gesetzt. Das ist eine Geschäftsregel, kein DB-Limit, und ich hatte
  keinen echten Grund für 1000 (eine Großbestellung könnte größer sein), also habe ich es entfernt.
- Ein vierter Test schickt einen `customerName` mit 256 Zeichen und erwartet `$.errors.customerName`.

Das dritte Review hat (ohne zu testen) vermutet, dass `"quantity": 1.9` still abgeschnitten werden könnte. Ich habe
es mit curl geprüft: `201 Created` mit `"quantity": 1`. Der Client wollte 1.9 und bekam 1, ohne Fehler. `@Positive`
kann das nicht erkennen, weil Jackson den Wert schon geändert hat, bevor die Validierung läuft. Fix:
`spring.jackson.deserialization.accept-float-as-int=false`. Jetzt kommt `400` mit `errors.quantity` zurück, über
denselben `InvalidFormatException`-Pfad, also musste der Handler nicht geändert werden. Ein fünfter Test deckt das ab.

Das vierte Review hat zwei letzte Punkte gefunden:
- Für `"quantity": 1.9` war die Meldung `"must be a valid number"` falsch, denn 1.9 *ist* eine Zahl. Der Handler
  wählt die Meldung jetzt anhand von `ife.getTargetType()`: `"must be a whole number"` für `Integer`, sonst
  `"must be a valid number"`.
- `@DecimalMin("0")` ist inklusiv, also hat ein Preis von `0` eine kostenlose Bestellung angelegt. Ich habe
  entschieden, dass kostenlose Bestellungen nicht erlaubt sind, und es in `@Positive` geändert. Die DB erlaubt
  weiterhin `price >= 0`, und das ist in Ordnung: Die API darf strenger sein als die Datenbank. Ein sechster Test
  prüft die Grenze (`"price": 0` → `400`).

Ein dritter Test schickt `"price": "abc"`. Mit auskommentiertem neuen Handler schlug er mit
`No value at JSON path "$.errors.price"` fehl: Der Status war schon `400`, nur die Information zum Feld fehlte.

Jetzt gibt jeder ungültige Request von oben `400` zurück, zum Beispiel mit `"errors": {"quantity": "must not be null"}`.

**Außerdem gelernt:**
- `@NotBlank` enthält schon `@NotNull` und `@NotEmpty`. Alle drei zu setzen ergibt drei doppelte Meldungen.
- Zahlen-Constraints wie `@Positive` ignorieren `null`, also brauchen sie zusätzlich `@NotNull`.
- `Collectors.toMap` wirft bei einem doppelten Key, außer man gibt eine Merge-Funktion mit, wie `(first, second) -> first`.
- JUnit **Failure** = eine Assertion war falsch. **Error** = der Test ist mit einer Exception abgestürzt.
- MockMvc hat kein Tomcat. Eine nicht behandelte Exception landet direkt im Test, statt ein `500` zu werden.
- Keine exakten Validierungsmeldungen in Tests prüfen. Sie hängen von der Locale ab, also `.exists()` verwenden.
- „Port 8080 already in use" war mein Docker-Container `app`. Fix: `docker compose stop app`.
- In PowerShell macht `\"` in curl-JSON den Body kaputt und gibt ein irreführendes `400`. Das JSON stattdessen in
  `curl.exe --data-binary "@-"` pipen.
- Spring Boot 4 nutzt **Jackson 3**: Das Paket ist `tools.jackson...`, nicht `com.fasterxml.jackson...`.
- `@Digits` zählt nur Ziffern, es prüft nicht das Vorzeichen. Als ich `@DecimalMin("0")` dadurch ersetzt habe, wäre
  `-5` wieder durchgekommen. Annotationen stapeln sich: Jede prüft eine Regel.
- Eine exakte Meldung im Test ist in Ordnung, wenn **ich** die Meldung geschrieben habe (`"must be a valid number"`).
  Nur die eingebauten Meldungen von Bean Validation hängen von der Locale ab.
- `isBadRequest()` allein kann aus dem falschen Grund bestehen. Mein Test für lange Namen schickte zuerst kaputtes
  JSON (`%s` ohne Anführungszeichen), bekam ein `400` vom JSON-Parser, und erst `$.errors.customerName` zeigte, dass
  die Validierung nie gelaufen war.
- Ein stiller falscher Wert ist schlimmer als ein Fehler. Niemand merkt, dass aus `1.9` eine `1` wird.
- Ein Review-Kommentar ist eine Hypothese, keine Tatsache. Der Reviewer war sich nicht sicher, also habe ich es mit
  einem curl selbst getestet.
- Eine Fehlermeldung muss für jede Eingabe stimmen, die sie erreicht. Prüfe sie an echten Beispielen (`1.9`, `"abc"`),
  nicht nur an dem einen, das du im Kopf hattest.
- Limits wie `VARCHAR(255)` kommen aus der Datenbank. Limits wie „keine kostenlosen Bestellungen" sind
  Geschäftsregeln und brauchen eine bewusste Entscheidung plus einen Grenzwerttest.

**Konzept:** An der Tür validieren und die Datenbank als letzte Verteidigungslinie behalten. Die API sollte ungültige
Eingaben früh ablehnen, mit einem klaren `4xx`, das sagt, was zu korrigieren ist. Datenbank-Constraints schützen die
Daten weiterhin, falls etwas an der API vorbeikommt, aber sie sollten nie diejenigen sein, die dem Client antworten.

## #13 — POST /orders konnte jede Bestellung überschreiben (2026-11-17)

**Commit:** `fix(order): prevent POST /orders from overwriting existing orders`

**Symptom:** Ich habe `POST /orders` mit einem zusätzlichen Feld `"id"` im JSON-Body geschickt:
- `"id": 999` (keine solche Bestellung) → `500 Internal Server Error` statt einer neuen Bestellung.
- `"id": 1` (eine existierende Bestellung) → `201 Created`, aber es wurde keine neue Bestellung angelegt. Bestellung 1
  wurde mit meinen Daten **überschrieben**. Jeder konnte die Bestellung eines anderen ändern, zum Beispiel ihren Preis
  auf `0` setzen. Auch ihr `createdAt` wurde durch `now()` ersetzt, die Bestellung verlor also ihr echtes
  Erstellungsdatum.

**Ursache:** Der Controller hat die JPA-Entity `Order` als Request-Body verwendet (`@RequestBody Order`), also
kontrollierte der Client *jedes* Feld der Entity, nicht nur die, die er sollte. Zwei Verhaltensweisen kamen zusammen:
1. `Order` hat kein `setId()`, aber Jackson schreibt den JSON-Wert trotzdem in das private Feld `id`, weil das Feld
   einen Getter hat. So kam die `id` des Clients in die Entity.
2. `repository.save(order)` schaut auf die ID. Ist sie nicht `null`, denkt Spring Data, dass die Bestellung schon
   existiert, und führt ein *Merge* (`UPDATE`) statt eines `INSERT` aus. Mit ID 999 fand Hibernate keine Zeile zum
   Aktualisieren und warf eine Exception (das 500). Mit ID 1 fand es die Zeile und aktualisierte sie.

Das nennt man **Mass Assignment**: Die API akzeptiert mehr Felder, als sie sollte, und das Datenbankmodell wird als
API-Vertrag nach außen gegeben.

**Fix:** Ich habe den API-Vertrag mit DTOs (Java Records) vom Datenbankmodell getrennt:
- `CreateOrderRequest`: nur die Felder, über die der Client entscheiden darf (`customerName`, `item`, `quantity`,
  `price`). Keine `id`, kein `createdAt`.
- `OrderResponse`: was der Client sieht, inklusive des berechneten `total`.
- `OrderMapper` (eine zustandslose `@Component`) wandelt Request → Entity und Entity → Response um. Der Controller
  nimmt `Order` nicht mehr entgegen und gibt es nicht mehr zurück.

Spring Boot ignoriert unbekannte JSON-Felder, also wird eine `"id"` im Body jetzt einfach verworfen. Überprüft mit
curl (`POST` mit `"id": 1` legte eine neue Bestellung 2 an, Bestellung 1 unverändert) und einem Integrationstest
`postWithClientIdDoesNotOverWriteExistingOrder`. Ich habe ihn gegen den alten Code scheitern sehen
(`Expected: not <2> but: was <2>`), bevor ich ihn grün gemacht habe.

**Außerdem gelernt:**
- Ein Test muss **aus dem richtigen Grund** fehlschlagen. Meine ersten beiden „scheitern sehen"-Versuche schlugen aus
  anderen Gründen fehl (ein `400` von einem kaputten GET, dann „Ambiguous mapping" durch zwei `@PostMapping`-Methoden
  auf derselben URL).
- Ein Hamcrest-Matcher `jsonPath(...)` prüft gar nichts, wenn er nicht in `.andExpect(...)` steht.
- Text Blocks brauchen `%d` + `.formatted(value)`, um einen Wert einzufügen. `"id": id` schickt einfach den Text `id`.
- Die laufende App muss neu gestartet werden, um Codeänderungen zu übernehmen. Ich habe zuerst alten Code getestet
  und war verwirrt.
- Eine Identity-Sequenz liefert den *nächsten* Wert, nicht `max + 1`. Lücken in IDs sind normal.

**Konzept:** Die API ist ein Vertrag mit der Außenwelt; die Entity ist ein internes Speicherdetail. Hält man sie
getrennt, kann ein Client nur schicken, was man ausdrücklich erlaubt, und das Datenbankschema kann sich ändern, ohne
Clients kaputt zu machen.

---

## #12: Grüne Tests, kaputtes Upgrade (2026-11-17)

**Commit:** `fix(order): migrate existing databases to Flyway with idempotent V2`

**Symptom:** PR #7 hat jede Prüfung bestanden (Tests, CodeQL, Trivy). Das Claude-Review hat ihn trotzdem markiert:
*„Upgrade path breaks every existing database."* Das Postgres meines kind-Clusters hat ein 50 Tage altes
PersistentVolume mit einer Tabelle, die Hibernate angelegt hat, ohne `flyway_schema_history`. Das neue Image zu
deployen hätte die Pods in eine Crash-Schleife geschickt, derselbe Fehler wie #11, aber diesmal mit Daten, die ich
nicht einfach mit `down -v` wegwerfen konnte.

**Ursache:** Meine Tests haben nur den Pfad der *Neuinstallation* bewiesen. Testcontainers startet immer mit einer
leeren Datenbank, also läuft V1 immer sauber. Den *Upgrade*-Pfad (eine existierende Datenbank, die vor Flyway
angelegt wurde) hat nichts getestet.

**Fix:**
1. Erst geschaut, dann repariert. Ich habe die Zeilen gezählt, die gegen die neuen Regeln verstoßen würden:
   `SELECT count(*) FILTER (WHERE price IS NULL) ... FROM orders;` → 2 Zeilen, 0 Verstöße, also war keine
   Datenbereinigung nötig.
2. `SPRING_FLYWAY_BASELINE_ON_MIGRATE: "true"` nur in `k8s/configmap.yaml` eingeschaltet, nie in
   `application.properties`. Baseline markiert V1 auf dem Cluster als erledigt, ohne es auszuführen.
3. V2 geschrieben, das die Constraints hinzufügt, die V1 versprochen hat. Es muss auf beiden Arten von Datenbank
   funktionieren:
   - Auf kind: per Baseline markiert, ohne Constraints.
   - Auf neuen Datenbanken: V1 hat sie schon hinzugefügt, also schlägt ein einfaches `ADD CONSTRAINT` mit
     `already exists` fehl.

   Also ist V2 idempotent: `SET NOT NULL` und `SET DEFAULT` können gefahrlos wiederholt werden, und jeder CHECK ist
   `DROP CONSTRAINT IF EXISTS` gefolgt von `ADD CONSTRAINT`.
4. Das Baseline-Flag nach dem Rollout entfernt. Es zählt nur, wenn es keine History-Tabelle gibt, und wenn es an
   bliebe, würde es still die nächste falsche Datenbank per Baseline markieren.

Überprüft mit `flyway_schema_history` und `\d orders` auf beiden Datenbanken:

| | Lokal (compose) | Cluster (kind) |
|---|---|---|
| V1 | `SQL` | `BASELINE` |
| V2 | `SQL` | `SQL` |
| Schema | dieselben NOT NULLs, Default und CHECKs | dasselbe, und die 2 existierenden Zeilen blieben erhalten |

**Außerdem gelernt:**
- Nie eine Migration ändern, die schon gelaufen ist. Flyway speichert ihre Checksumme, und jede Datenbank, die sie
  ausgeführt hat, verweigert den Start. Jede Änderung kommt in eine neue `V<n>`-Datei.
- In `ALTER TABLE` macht jede durch Komma getrennte Aktion genau eine Sache, und ein CHECK gehört zur Tabelle, nicht
  zu einer Spalte.
- `kind load docker-image` ist nötig, weil kind lokale Images nicht sieht. `rollout restart` ist nötig, weil sich der
  Tag `:local` nicht geändert hat.
- Einmalige Schritte als getrennte Commits behalten (Flag an, dann Flag aus), damit die History das Vorgehen zeigt.

**Konzept:** Eine Schemaänderung hat zwei Pfade, Neuinstallation und Upgrade, und Tests decken meistens nur den ersten
ab. Eine Migration muss *jeden* existierenden Zustand in denselben Endzustand bringen; genau das bedeutet idempotent.

---

## #11: Die Migration, die nie lief (2026-11-16)

**Commit:** `feat(order): manage schema with Flyway migrations`

**Symptom:** `./mvnw spring-boot:run -pl services/order` schlug zuerst mit einem unerwarteten Fehler fehl:
`password authentication failed for user "orderflow"`. Nachdem ich das behoben hatte, kam der Fehler, den ich erwartet
hatte: `Failed to initialize dependency 'flywayInitializer'`. Das letzte `Caused by:` sagte: found non-empty schema
"public" but no schema history table. Use baseline() or set baselineOnMigrate to true.

**Ursache:** Zwei getrennte Probleme.
1. Zwei Programme lauschten auf Port 5432: das Postgres in Docker und ein Postgres, das direkt unter Windows
   installiert war. `localhost:5432` erreichte das unter Windows, und das hat keinen Benutzer `orderflow`.
2. Hibernate (`ddl-auto=update`) hatte die Tabelle `orders` schon angelegt, aber Flyway hatte keine History. V1
   auszuführen wäre mit `relation "orders" already exists` fehlgeschlagen, also hat Flyway sich geweigert. Als ich
   `baseline-on-migrate=true` erzwungen habe, hat Flyway V1 als ausgeführt markiert, **ohne es auszuführen**: Die
   History sagte `BASELINE`, `\d orders` zeigte kein NOT NULL, keinen CHECK und keinen Default, und die App **startete
   trotzdem grün**, weil `validate` nur Typen prüft.

**Fix:** Den Windows-Postgres-Dienst gestoppt und auf manuellen Start gesetzt (Admin-PowerShell). Die
Entwicklungsdatenbank mit `docker compose down -v` zurückgesetzt, damit die alte Tabelle nicht überlebt, und dann
Flyway von Grund auf migrieren lassen. Überprüft mit `flyway_schema_history`, das `type = SQL` zeigt, und
`\d orders`, das die NOT NULLs, `DEFAULT now()` und beide `Check constraints` auflistet.

**Außerdem gelernt:**
- „Auth failed" kann *falscher Server* bedeuten, nicht falsches Passwort. `netstat -ano` + `Get-Process -Id` haben
  gezeigt, wem der Port gehört. Einen Windows-Dienst zu stoppen braucht eine Admin-PowerShell.
- Das **letzte** `Caused by:` in einem Spring-Stacktrace lesen; die oberste Zeile ist nur die Hülle.
- `ddl-auto=validate` prüft Tabellen, Spalten und Typen, nicht Constraints, Nullbarkeit oder Identity.
- `down -v` ist nur für die Entwicklung in Ordnung. In Produktion würde ich bewusst eine Baseline setzen und dann ein
  V2 schreiben, das die fehlenden Constraints hinzufügt. Datenbankregeln gelten für alle Daten, nicht nur für neue:
  Alte Daten müssen bereinigt werden, bevor eine neue Regel hinzugefügt werden kann.

**Konzept:** Die Schema-History-Tabelle ist eine *Aufzeichnung*, welche Migrationen gelaufen sind, und Flyway vertraut
ihr, ohne das echte Schema zu prüfen. Baseline schreibt diese Aufzeichnung, ohne die Arbeit zu machen, also können
Aufzeichnung und Realität still auseinanderlaufen. Den Start zu verweigern ist die sichere Voreinstellung, wenn der
Zustand unbekannt ist.

---
## #10: 12 CVEs, um die ich nie gebeten habe (2026-10-31)

**Commit:** `fix(deps): bump Spring Boot to 4.1.2 to patch critical CVEs`

**Symptom:** Ich habe einen Trivy-Image-Scan zur CI hinzugefügt, und der erste Lauf wurde rot. Das Log sagte nur
`Process completed with exit code 1`, keine Liste, was falsch war. Die Funde standen im Security-Tab: 6 CRITICAL und
6 HIGH, alle in `app.jar/BOOT-INF/lib/`: `tomcat-embed-core` 11.0.22 (4 kritisch), `spring-webmvc` 7.0.8 (2 kritisch),
`jackson-core`/`jackson-databind` 3.1.4 (5 hoch), `postgresql` 42.7.11 (1 hoch). Das Base-Image (Ubuntu 26.04) war
sauber. Jedes Problem lag in meinem JAR.

**Ursache:** Tomcat, Spring MVC und Jackson stehen gar nicht in meiner `pom.xml`. Es sind transitive Abhängigkeiten:
Ich deklariere `spring-boot-starter-webmvc` und `spring-boot-starter-data-jpa`, und die ziehen sie rein. Den
Postgres-Treiber deklariere ich zwar, aber ohne `<version>`. Keine dieser Versionen habe also ich gewählt, sie werden
alle vom `spring-boot-starter-parent` (der BOM) gewählt. Ich habe also ausgeliefert, was 4.1.0 entschieden hatte, und
4.1.0 war alt geworden. Die CI war die ganze Zeit über Wochen grün. Grün hieß nur „es kompiliert und die Tests laufen
durch", nicht „es ist sicher, das zu betreiben".

**Fix:** Eine Zeile: Parent `4.1.0` -> `4.1.2`. Zuerst wollte ich auf 4.1.1, aber 4.1.2 war schon draußen, und ein
Vergleich der beiden `spring-boot-dependencies`-POMs zeigte, dass 4.1.2 jede verwundbare Bibliothek weiter anhebt
(Tomcat 11.0.27, Spring 7.0.10, Jackson 3.1.7, Postgres-Treiber 42.7.14). Keine `<version>`-Overrides für einzelne
Bibliotheken: Tomcat von Hand zu überschreiben würde die heutige CVE beheben, aber dann verwaltet der Parent ihn nicht
mehr, und ich müsste für immer daran denken.

**Überprüft:** Lokal hat `./mvnw verify` kompiliert und die Unit-Tests bestanden, aber `OrderApiIT` schlug mit
`Could not find a valid Docker environment` fehl, weil Docker Desktop nicht lief (Testcontainers braucht es). Die
echte Prüfung ist der PR: Der Image-Scan muss mit 0 CRITICAL/HIGH grün werden.

**Außerdem gelernt:**
- Trivy mit `format: sarif` ignoriert `severity: CRITICAL,HIGH` für den Report und lädt alles hoch (auch MEDIUMs). Es
  braucht `limit-severities-for-sarif: true`, damit der Security-Tab zu dem passt, was den Build scheitern lässt.
- `ignore-unfixed: true`: nur bei CVEs fehlschlagen, für die es eine gefixte Version gibt. Eine CVE ohne Fix ist etwas
  zum Beobachten, nicht etwas, worauf ich heute reagieren kann.
- Der Claude-Review-Job schlug mit `401 Unauthorized - Claude Code is not installed on this repository` fehl. Das
  OAuth-Token-Secret reicht nicht, die Claude-GitHub-App muss auch im Repo installiert sein.
- Dependabot hätte genau dieses Update als PR geöffnet. Der Scanner findet das Problem, Dependabot verhindert, dass es
  zurückkommt.

**Konzept:** Der meiste Code, den ich ausliefere, ist nicht meiner. Meine `pom.xml` listet ein paar Starter, aber das
JAR enthält Dutzende Bibliotheken, die ich nie gewählt habe, und jede kann schlecht werden, nachdem ich aufgehört habe
hinzuschauen. Sicherheit ist kein Zustand, in dem der Build ist, sie verfällt mit der Zeit, also muss der Scan auch
auf unverändertem Code weiterlaufen.

---

## #9: Grüner Build, null Tests (2026-10-11)

**Commit:** `test(order): add Testcontainers integration test for create and fetch`

**Symptom:** Ich habe `./mvnw test` ausgeführt und `BUILD SUCCESS` bekommen, aber im Log gab es keine Zeile
`Tests run:`: Mein neuer Test `OrderApiIT` ist nie gelaufen. Eine CI-Pipeline, die auf diesem Befehl aufbaut, wäre für
immer grün geblieben und hätte nichts getestet.

**Ursache:** 1. Surefire (Phase `test`) führt nur `*Test`, `*Tests`, `Test*`, `*TestCase` aus. `*IT`-Klassen gehören
zu Failsafe (Phase `integration-test` / `verify`), das standardmäßig nicht aktiv ist. 2. Surefire schlägt nicht fehl,
wenn es 0 Tests findet. Also sieht „nichts ist gelaufen" genauso aus wie „alles bestanden".

**Fix:** Ich habe zusätzlich `maven-failsafe-plugin` mit beiden Goals hinzugefügt: `integration-test` führt die Tests
aus, `verify` lässt den Build scheitern, wenn einer fehlgeschlagen ist (ohne das gibt ein roter Test trotzdem
`BUILD SUCCESS`). Ohne `<version>`, weil der Spring-Boot-Parent sie verwaltet.

**Überprüft:** `./mvnw -pl services/order verify` zeigt jetzt `failsafe:3.5.6:integration-test` mit
`Tests run: 1, Failures: 0` für `OrderApiIT`, dann `failsafe:3.5.6:verify`. Dann habe ich den Test absichtlich kaputt
gemacht: `.value("Tila")` in `.value("Bob")` geändert, und er wurde rot (erwartet `Bob`, tatsächlich `Tila`).
Zurückgeändert, wieder grün. Ein Test, den ich nie scheitern gesehen habe, könnte nichts testen.

**Außerdem gelernt:**
- Der Test läuft über Testcontainers gegen ein echtes `postgres:18` (dasselbe Image wie im StatefulSet), nicht gegen
  H2. H2 ist eine andere Engine, die so tut, als wäre sie Postgres: anderes SQL, andere DDL aus `ddl-auto`, kein
  `SKIP LOCKED` so wie in Postgres, kein WAL für Debezium. Grün auf H2 kann trotzdem kaputt auf Postgres bedeuten.
- `@ServiceConnection` ersetzt meine Datasource-Konfiguration: Das Log zeigte `jdbc:postgresql://localhost:49588/test`,
  einen zufälligen Port und eine Datenbank namens `test`, nicht mein `DB_HOST`/`DB_NAME`. Ryuk ist der zusätzliche
  Container, der aufräumt, auch wenn der Test abstürzt.
- `standaloneSetup(new OrderController())` ist ein Unit-Test (kein Spring, keine DB). `@SpringBootTest` +
  `@AutoConfigureMockMvc` startet die ganze App gegen den Container. Beim ersten Versuch habe ich beides vermischt.
- Nicht die ID aus einem früheren Lauf hartcodieren: Die Datenbank wählt sie. Aus der echten Antwort lesen
  (`andReturn()` -> `getContentAsString()` -> `JsonPath.read(body, "$.id")`), und Anlegen + Abrufen in einem Test
  behalten, weil JUnit keine Testreihenfolge garantiert.
- Testcontainers 2.x hat Dinge umbenannt: Die Artefakte heißen `testcontainers-postgresql` /
  `testcontainers-junit-jupiter`, die Klasse liegt in `org.testcontainers.postgresql`. Die meisten Tutorials zeigen
  noch die alten Namen, start.spring.io nicht.

**Konzept:** Ein grünes Signal bedeutet nur etwas, wenn es auch hätte rot sein können. „0 Tests gelaufen" und „alle
Tests bestanden" geben dasselbe `BUILD SUCCESS` aus, also braucht jede Prüfung einen Beweis, dass sie gelaufen ist
und dass sie fehlschlagen kann.

---

## #8: Ein NEIN Reserve (2026-10-06)

**Commit:** `fix(k8s): add startupProbe so liveness cannot kill a booting pod`

**Symptom:** Nichts ist kaputtgegangen. Das ist ein Bug, der noch nicht passiert war. Während des Break-Things-Labs in
Schritt 13 habe ich neue Pods starten sehen: Sie gingen nach 28-31s von 0/1 auf 1/1. Meine Liveness-Probe fängt bei 15s
an zu prüfen, also kam die Bootzeit der App dem Moment nahe, in dem Liveness sie killen würde. Das war schon in #7 als
knappe Reserve markiert, und mit wachsender App würde es nur schlimmer, also habe ich es behoben, bevor daraus ein
echter Ausfall wurde.

**Ursache:** Die App bootet jetzt in ~28-31s, aber Liveness fing bei 15s an und startet nach 3 NEINs hintereinander
neu, alle 10s: 15 + 10 + 10 = 35s. Während des Boots bekam sie 2 NEINs (bei 15s und 25s) und das JA bei 35s. Der Pod
hat mit einem NEIN Reserve überlebt. Liveness kann „bootet noch" nicht von „eingefroren" unterscheiden, beides sieht
aus wie keine Antwort. Wird der Boot ~5s langsamer (mehr Code, langsamere Maschine), wird jeder neue Pod beim Booten
gekillt, bootet erneut, wird wieder gekillt: eine Neustartschleife.

**Fix:** Eine `startupProbe` auf `/actuator/health/liveness` hinzugefügt: period 3s x failureThreshold 20 = ~61s
Boot-Budget (etwa das Doppelte der Bootzeit). Liveness und Readiness sind pausiert, bis sie einmal JA sagt, dann tritt
sie ab. `initialDelaySeconds` von Liveness ging von 15 auf 0, weil sie die Bootzeit nicht mehr raten muss. Mein erster
Versuch war period 3 x threshold 10 (von Readiness kopiert) = 31s, also null Reserve. Eine fehlgeschlagene
startupProbe startet den Container genau wie Liveness neu, also braucht sie eine echte Reserve.

**Überprüft:** Vor dem Fix zeigte `kubectl get events --field-selector reason=Unhealthy` beim Booten eines neuen Pods
ein `Liveness probe failed ... connection refused` (kein Neustart, aber ein NEIN näher dran). Nach dem Rollout zeigen
die neuen Pods 8x `Startup probe failed ... connection refused` (harmlos, 8 von 20 erlaubt), null
`Liveness probe failed`, 0 Neustarts. `kubectl describe pod` listet alle drei Probes.

**Außerdem gelernt (Rest des Labs):**
- Einen API-Pod löschen: Das ReplicaSet erstellt in derselben Sekunde einen neuen mit neuem Namen, aber er ist erst
  nach ~32s Ready. Mit 2 Replicas: 0 Fehler. Mit 1 Replica wäre es ein Ausfall von ~32s. Selbstheilung ist nicht Zero
  Downtime, Redundanz ist es.
- `postgres-0` löschen: derselbe Name, dieselbe Festplatte (PVC), neue IP (`.7` -> `.16`). Ergebnis: 1x 500, dann 18s
  überhaupt keine Antwort, dann hat es sich geheilt, ohne die API neu zu starten (Hikari hat die toten Verbindungen
  weggeworfen). Die API blieb die ganze Zeit 1/1 Ready. Ein Ausfall ist oft ein Hängen, kein Fehler, und ein Hängen
  ist das, was Nutzer zweimal auf „Bezahlen" klicken lässt.
- Meine erste Persistenzprüfung gab `[]` zurück und bewies nichts, weil die Tabelle schon leer war. Zuerst Testdaten
  anlegen: Ein Experiment, das nicht scheitern kann, beweist nichts.
- `kubectl scale` auf 4 startet beide neuen Pods gleichzeitig (Skalieren ist kein Rollout). Herunterskalieren killt
  zuerst die neuesten Pods. Das nächste `kubectl apply` setzt die Replicas zurück auf das, was in der Datei steht: Die
  Datei ist die Wahrheit.
- Kaputter Readiness-Pfad (`/actuator/health/nonsens`): Der Rollout blieb hängen mit 1 neuen Pod auf 0/1, und die 2
  alten Pods haben weiter bedient. Kein Nutzer hat es gemerkt. Vergleiche mit #4, wo eine kaputte Liveness alles
  lahmgelegt hat. Das Probe-Event sagte `statuscode: 404` = die App ist in Ordnung, die URL ist falsch.
- Reihenfolge der Reparatur um 3 Uhr nachts: `kubectl rollout undo`, um die Blutung zu stoppen, dann die Datei
  korrigieren und `apply`, damit Git und Cluster übereinstimmen. `kubectl diff -f` ohne Ausgabe = synchron (unter
  Windows braucht es Gits `diff.exe` im PATH).

**Konzept:** Ein Health Check, der Dinge neu startet, muss „langsam" von „tot" unterscheiden können. Kann er das nicht,
wird die Heilung zur Krankheit: Die Neustartschleife wird von der Prüfung selbst verursacht. Gib dem Boot ein eigenes
Budget (startupProbe) und halte die Laufzeitprüfung streng.

---

## #7: Ein Bug mit 0 Fehlern (2026-10-04)

**Commit:** `feat(k8s): add preStop sleep and termination grace period for graceful rollouts`

**Symptom:** Ich habe erwartet, dass bei einem Rolling Update einige Requests fehlschlagen, weil der Pod SIGTERM
bekommt, während der Service ihm noch Requests schickt. Ich habe aus einem Pod im Cluster eine curl-Schleife gegen
`http://orderflow-api/orders` laufen lassen, während `kubectl rollout restart` lief. Ergebnis: 18.400 Requests,
0 Fehler. Das eine `000`, das ich gesehen habe, kam vor dem Start des Rollouts, nicht währenddessen. Der Bug, den ich
beheben wollte, ist also nie aufgetaucht.

**Ursache:** Seit 3.4 nutzt Spring Boot standardmäßig `server.shutdown=graceful`: Bei SIGTERM nimmt es keine neuen
Requests mehr an und wartet, bis laufende Requests fertig sind, bevor es sich beendet. Die Standardeinstellungen für
Rolling Updates (`maxSurge=1`, `maxUnavailable=0` bei 2 Replicas) bedeuten, dass der neue Pod erstellt und Ready ist,
bevor der alte Pod gekillt wird. Auf meinem kind-Cluster mit einem Node wurde der Pod aus dem Service entfernt, bevor
die App aufhörte, Requests anzunehmen, also hat nie ein neuer Request einen Pod erreicht, der gerade herunterfährt.
Aber auf einem echten Cluster mit vielen Nodes muss jeder Node sein Routing aktualisieren (kube-proxy), und während
dieser Verzögerung kann ein neuer Request trotzdem beim alten Pod ankommen. Graceful Shutdown hilft hier nicht, weil
die App schon aufgehört hat, neue Requests anzunehmen, also wird dieser Request abgewiesen.

**Fix:** `lifecycle.preStop.sleep.seconds: 10` zum Container hinzugefügt. Der Pod wird sofort aus dem Service
entfernt, aber die App bekommt SIGTERM erst nach 10 Sekunden, also bedient sie weiter, während jeder Node sein Routing
aktualisiert. `terminationGracePeriodSeconds` auf 45 erhöht, weil der Grace-Countdown vor preStop beginnt: Er muss den
Sleep von 10s plus das eigene Herunterfahren der App abdecken.

**Überprüft:** Der erste `rollout restart` nach dem Anwenden zeigte keine Wartezeit von 10s, weil die beendeten Pods
aus dem alten Template erstellt wurden, das kein preStop hatte. Der zweite Restart zeigte genau 10 Sekunden zwischen
`Terminating` und `Error` (aus AGE abgelesen), und die curl-Schleife hatte weiterhin 0 Fehler.

**Außerdem gelernt:** Der Status `Error` bei beendeten API-Pods ist Exit-Code 143 = 128 + 15 (SIGTERM). Die JVM beendet
sich bei SIGTERM immer so, also ist es kosmetisch, kein Bug. Ist die Grace Period kürzer als preStop (z. B. 5 < 10),
bekommt die App nicht einmal SIGTERM: Der Pod wird mitten im Sleep per SIGKILL beendet. Die Standardwerte für
`maxSurge`/`maxUnavailable` sind 25 %, auf- bzw. abgerundet: 1/0 bei 2 Replicas, aber 1/1 bei 4, also ändern sich die
Standardwerte beim Skalieren. `kubectl port-forward` hängt an einem Pod und stirbt, wenn dieser Pod beendet wird, also
müssen Lasttests während eines Rollouts aus einem Pod im Cluster laufen. Der Boot dauert jetzt ~25-30s, aber Liveness
beginnt bei 15s und ist einmal bei 20s fehlgeschlagen. Die Reserve ist knapp, also lohnt es sich, auf eine
startupProbe zurückzukommen.

**Konzept:** Einen Pod aus dem Service zu entfernen und den Pod zu stoppen passiert parallel, nicht nacheinander, also
ist das System nur eventually consistent darüber, wohin der Traffic geht. Eine 0 in einem kleinen Test beweist nicht,
dass die Race Condition weg ist, nur dass das Zeitfenster zu klein war, um sie zu treffen.

---

## #6: Der stille Fehler (2026-09-27)

**Commit:** `refactor: migrate from MySQL to PostgreSQL with persistent storage`

**Symptom:** Ich habe mysql.yaml geändert und kubectl apply ausgeführt. Der MySQL-Pod wurde gekillt und neu erstellt.
Alles sah gesund aus: Die API-Pods blieben 1/1 Ready ohne Neustarts, und /actuator/health/readiness sagte UP.
ABER als ich nachschauen wollte, was in der Tabelle orders steht, bekam ich einen Fehler: GET /orders gab HTTP 500
zurück: `Table 'orderflow.orders' doesn't exist`.

**Ursache:** MySQL hatte kein Volume, also lebten die Daten im Pod. Als apply den Pod ersetzt hat, startete der neue
mit einer frischen, leeren Datenbank. Hibernates `ddl-auto=update` legt Tabellen nur beim Start der API an, also hat
die laufende API nie bemerkt, dass die Tabelle weg war. Und die Health Checks haben es nicht erkannt, weil sie nur
prüfen, ob der Prozess läuft, nicht ob die Tabelle existiert, die die App braucht.

**Fix:** Schneller Fix: `kubectl rollout restart deploy/orderflow-api`, damit die API neu startet und ddl-auto die
Tabelle wieder anlegt. Echter Fix: auf Postgres als StatefulSet mit persistentem Volume (volumeClaimTemplates)
umgestiegen, damit die Daten außerhalb des Pods leben.

**Überprüft:** eine Bestellung angelegt, `kubectl delete pod postgres-0` ausgeführt, und die Bestellung war noch da,
als der Pod wieder hochkam, ohne die API neu zu starten.

**Außerdem gelernt:** MySQL hatte keine Readiness-Probe, also zeigte es nach ~3 Sekunden 1/1, bevor es wirklich bereit
war. Mit einem Deployment kann ein Rolling Update kurzzeitig zwei DB-Pods auf derselben Festplatte laufen lassen, was
die Daten beschädigt. Ein StatefulSet stoppt den alten Pod, bevor es den neuen startet, und hängt dieselbe Festplatte
wieder an, statt sie zu kopieren.

**Konzept:** 1. Ein Health Check sagt dir, dass der Prozess läuft, nicht dass alles funktioniert, wovon er abhängt.
2. Pods sind Wegwerfware, also müssen Daten außerhalb des Pods leben, auf einem persistenten Volume.

---
## #5: Der Absturz, den niemand bemerkt hat (2026-09-26)

**Commit:** `feat(k8s): add resource requests and limits`

**Symptom:** Break-it-Lab: Ich habe das Memory-Limit auf 40Mi gesetzt und angewendet. Der neue Pod wurde immer wieder
per OOMKill beendet, aber die zwei alten Pods blieben die ganze Zeit `1/1 Running`:

```text
$ kubectl get pods -w
NAME                             READY   STATUS             RESTARTS      AGE
orderflow-api-57bc6bb646-mfzzg   1/1     Running            0             8m22s
orderflow-api-57bc6bb646-p8nhv   1/1     Running            0             7m15s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     Running            1 (3s ago)    5s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     OOMKilled          1 (4s ago)    6s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     CrashLoopBackOff   1 (5s ago)    10s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     Running            2 (13s ago)   18s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     OOMKilled          2 (16s ago)   21s
orderflow-api-5d9cc7cf9b-9lvmf   0/1     CrashLoopBackOff   2 (10s ago)   30s
```

Die alten Pods haben dank der Readiness-Probe überlebt, die sie davor geschützt hat, gekillt zu werden: Das Rolling
Update hat einen neuen Pod erstellt, und ein alter Pod darf erst gehen, wenn ein neuer Pod Ready ist
(+ `minReadySeconds`). Der neue Pod war nie Ready, also blieb der Rollout einfach hängen.

**Ursache:** Ein Limit von 40Mi, während die JVM schon im Leerlauf etwa 210Mi braucht, also hat der Kernel sie nach
~4s gekillt, bevor irgendeine Probe lief.

**Fix:** Mein erstes Limit war 256Mi. Ich habe den Speicherverbrauch der JVM mit
`kubectl exec deploy/orderflow-api -- cat /sys/fs/cgroup/memory.current` gemessen, und er lag bei etwa 222Mi (~87 %
des Limits, im Leerlauf), also habe ich es nochmal auf 512Mi erhöht, mit requests = limits. Jetzt sind es ~210Mi von
512Mi (~41 %), 0 Neustarts. Die Heilung ging zurück auf das alte ReplicaSet (`57bc6bb646`), gleiches Template =
gleicher Hash.

**Außerdem gelernt:**
- Der Unterschied zwischen `requests` (der Scheduler nutzt sie, um einen Node auszuwählen) und `limits` (der Kernel
  setzt sie durch), und was passiert, wenn CPU und Speicher das Limit erreichen: CPU wird gedrosselt (langsam),
  Speicher wird per OOMKill beendet (Exit 137).
- Das Java-Detail: Hat die JVM ihren Heap einmal vergrößert, gibt sie diesen Speicher selten zurück. Alles über dem
  Request ist „geliehener" Speicher, und eine JVM hält daran fest. Deshalb ist es für Java übliche Praxis,
  beim Speicher requests = limits zu setzen.
- Das heißt nicht, dass die QoS-Klasse Guaranteed ist. Dafür müssen requests und limits für Speicher **und** CPU
  gleich sein:

  ```text
  $ kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
  NAME                             QOS
  mysql-7b954db468-krbm2           BestEffort
  orderflow-api-57bc6bb646-mfzzg   Burstable
  orderflow-api-57bc6bb646-p8nhv   Burstable
  ```
- MySQL hat überhaupt keine `resources:`, also ist es BestEffort, der erste Pod, der entfernt wird, wenn dem Node der
  Speicher ausgeht.
- `kubectl top` funktioniert auf kind nicht (kein metrics-server); `cat /sys/fs/cgroup/memory.current` /
  `memory.max` schon.
- `kubectl exec deploy/...` hat während des Rollouts einen **alten** Pod erwischt und das alte Limit von 256Mi
  gezeigt. Prüfe, auf welchem Pod du bist.

**Konzept:** Ein Pod, der abstürzt, bevor er Ready wird, wird vom Rollout abgefangen, also bedienen die alten Pods
weiter. Die gefährlichen Ausfälle sind die, die nach Ready passieren (wie #4).

## #4: Der grüne Rollout, der alles lahmgelegt hat (2026-09-21)

**Commit:** `feat(k8s): add liveness/readiness probes and minReadySeconds`

**Symptom:** Break-it-Lab: Ich habe die Liveness-Probe auf einen falschen Pfad (`/actuator/health/nonsense`) zeigen
lassen und angewendet. Der Rollout wurde **erfolgreich abgeschlossen**, beide alten Pods wurden gelöscht, und eine
Minute später startete jeder `orderflow-api`-Pod in einer Schleife neu und landete in `CrashLoopBackOff`.

**Ursache:** Readiness und Liveness laufen unabhängig voneinander, jede mit ihrem eigenen Timer. Die neuen Pods haben
Readiness nach ~11s bestanden, also hat das Deployment sie als verfügbar gezählt und sofort die gesunden alten Pods
gekillt. Liveness fing erst bei 15s an zu urteilen und hat den Container nach 3 Fehlschlägen gekillt, bei ~35–40s
(`initialDelaySeconds + periodSeconds × (failureThreshold − 1)` + Zeit zum Herunterfahren). Da war der Rollout schon
fertig, und es gab keine gesunden Pods mehr, auf die man zurückfallen konnte.

**Fix:** Den Pfad zurückgesetzt und `minReadySeconds: 35` hinzugefügt: Ein neuer Pod muss 35s lang Ready bleiben
(über den Liveness-Kill bei ~40s hinaus), bevor der Rollout ihm vertraut und einen alten Pod entfernt. Überprüft: Der
nächste Rollout startete den zweiten neuen Pod 46s nach dem ersten (11s bis Ready + 35s Probezeit), und beide Pods
blieben bei 0 Neustarts.

**Außerdem gelernt:**
- **Liveness** = „hänge ich fest?" → ein Fehlschlag **startet** den Container **neu** (teuer). **Readiness** = „kann
  ich Traffic annehmen?" → ein Fehlschlag **nimmt den Pod nur aus dem Service** (billig, umkehrbar). Also muss
  Liveness die *geduldigere* der beiden sein. Mein erster Versuch (`period 1 × threshold 1`) hätte Pods bei einer
  einzigen GC-Pause gekillt.
- Liveness nie auf eine externe Abhängigkeit (DB) zeigen lassen. Ein DB-Ausfall würde jeden Pod gleichzeitig neu
  starten: ein Restart-Sturm. Neustarten repariert keine DB, die man nicht erreicht, genauso wenig wie ein Neustart
  des Laptops das WLAN repariert.
- Probes *fragen* nur. Sie reparieren nie etwas; Kubernetes reagiert nur auf die Antwort.
- `kubectl describe pod` zeigt die Standardwerte, die ich nicht gesetzt habe (`timeout=1s`, `#success=1`).
- CrashLoopBackOff wartet nach jedem Absturz länger (10s → 20s → 40s … 5 min).
- Ein Rollback auf ein identisches Pod-Template verwendet das alte ReplicaSet wieder (gleicher Hash), und genau so
  funktioniert auch `kubectl rollout undo`.
- Eine JVM, die mit SIGTERM gestoppt wird, beendet sich mit Code 143, den `kubectl get pods` als `Error` anzeigt. Hier
  ist das harmlos; Graceful Shutdown kommt später.
- `periodSeconds` von Readiness begrenzt die Zeit bis Ready: Eine Prüfung, die bei 1s fehlschlägt, wartet eine ganze
  Periode auf die nächste. Readiness von 10s × 3 auf 3s × 10 umgestellt (dasselbe 30s-Fenster bis zum „Traffic
  abgeben"), und die Zeit bis Ready sank von 11s auf 8–10s. Weil `minReadySeconds` ab Ready zählt, musste ich es neu
  prüfen und habe es auf 39 erhöht (Ready ~10s + 39 = 49s > Liveness-Kill ~40s).

**Konzept:** Ein falscher Health Check ist schlimmer als keiner, weil er aus einem gesunden System einen Ausfall macht.
„Einmal Ready" ist nicht dasselbe wie „gesund": Ein Deploy-Gate muss einen Pod lange genug beobachten, um Fehler zu
erkennen, die erst später auftauchen.

## #3: Das Secret, das keins war (2026-09-20)

**Commit:** `feat: order service with Docker and Kubernetes manifests`

**Symptom:** Nachdem ich die Konfiguration in `configmap.yaml` + `secret.yaml` aufgeteilt hatte, funktionierte die App
weiter, aber `kubectl get secret orderflow-secret -o jsonpath='{.data}'` zeigte **fünf** Keys: `DB_USER`,
`DB_PASSWORD`, `DB_USERNAME`, `username`, `password`.

**Ursache:** Zwei Probleme übereinander. (1) `kubectl apply` kann Keys, die aus einem `stringData`-Manifest entfernt
wurden, nicht aufräumen: Die Last-applied-Annotation speichert `stringData`, während das Objekt base64-`data`
speichert, also tauchen gelöschte Keys nie im Diff auf und sammeln sich einfach an. (2) Es war unsichtbar, weil
`application.properties` Standardwerte nutzt: `${DB_USER:orderflow}` fällt still auf denselben Wert zurück, also hat
ein kaputtes Secret trotzdem „funktioniert".

**Fix:** `kubectl delete secret orderflow-secret`, neu angewendet, und die Keys korrigiert (Key = Name der
Umgebungsvariable, Wert = Secret). Überprüft mit `kubectl exec deploy/orderflow-api -- printenv | Select-String "DB_"`,
das genau fünf Variablen zeigt.

**Außerdem gelernt:** Umgebungsvariablen aus ConfigMaps/Secrets werden **beim Containerstart** injiziert, nie live
aktualisiert. Ändert man eine, passiert nichts, bis die Pods neu starten.

**Konzept:** Stiller Fehler durch Standardwerte als Fallback. Ein System kann korrekt aussehen, weil der falsche Weg
zufällig dieselbe Antwort liefert. Korrektheit, die du nicht *bewiesen* hast, ist Korrektheit, die du nicht hast.

## #2: Der Cluster, der sich selbst repariert hat (2026-09-20)

**Commit:** (keine Codeänderung)

**Symptom:** Nach 3 Wochen Pause und einem Docker-Neustart zeigten die `orderflow-api`-Pods `Error` mit steigenden
RESTARTS, während `mysql` auf `Running` stand. AGE blieb bei 25 Tagen.

**Ursache:** Kubernetes hat kein `depends_on`. MySQL ist flüchtig (kein Volume), also hat es ~60s mit der
Neuinitialisierung verbracht und Verbindungen abgelehnt. Spring Boot schlägt bei einer nicht erreichbaren Datasource
sofort fehl, also hat sich die App beendet, und das Kubelet hat den Container neu gestartet, mit Backoff.

**Fix:** Keiner nötig. Sobald MySQL lief, war der nächste Neustart erfolgreich, und beide Pods gingen auf
`1/1 Running`. Die richtige Absicherung ist eine Readiness-Probe (siehe #4).

**Außerdem gelernt:** Steigende RESTARTS bei gleichbleibendem AGE bedeuten, dass das **Kubelet** den *Container an Ort
und Stelle* neu gestartet hat. Ein neuer *Pod* (AGE zurückgesetzt) kommt nur vom ReplicaSet, wenn ein Pod gelöscht
wird oder sein Node stirbt. Ein kind-Cluster ist nur ein Docker-Container: `docker start orderflow-control-plane`
holt ihn zurück.

**Konzept:** Konvergenz durch Wiederholung. Es gibt keine Reihenfolgegarantien zwischen Komponenten; das System
versucht es so lange erneut, bis der Ist-Zustand dem Soll-Zustand entspricht.

## #1: Die erste Crash-Schleife: „Connection refused" (2026-08-25)

**Commit:** `feat: order service with Docker and Kubernetes manifests`

**Symptom:** Erstes `kubectl apply` des Deployments: Die Pods gingen direkt in `CrashLoopBackOff`.

**Ursache:** Den Stacktrace von unten nach oben gelesen (`docker run --rm orderflow-api:local`): MySQL
`Connection refused`. Die App hatte `DB_HOST` standardmäßig auf `localhost`, aber in einem Pod ist `localhost` der Pod
selbst, und es gab keine DB im Cluster.

**Fix:** MySQL im Cluster hinter einem Service namens `mysql` betrieben und `DB_HOST=mysql` usw. über eine ConfigMap +
Secret mit `envFrom` injiziert. Keine Codeänderung nötig, weil die App über Umgebungsvariablen gesteuert wird.
Überprüft mit `kubectl port-forward` + `curl.exe /actuator/health`, das `UP` zurückgab.

**Außerdem gelernt:** YAML-Maps vs. Listen (`-` nur für Listeneinträge wie `containers`, `envFrom`), Zahlen, die
Strings sein müssen, in Anführungszeichen setzen (`"3306"`), `stringData` unterscheidet Groß- und Kleinschreibung, und
in PowerShell ist `curl` ein Alias, also `curl.exe` verwenden.

**Konzept:** Service Discovery. Pods finden sich über den Service-Namen per Cluster-DNS, nie über `localhost` oder IP.
