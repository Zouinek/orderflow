# 🧭 Entscheidungen

🇬🇧 [English](../decisions.md) · 🇩🇪 Deutsch

Warum OrderFlow so gebaut ist, wie es ist: ein Eintrag pro Entscheidung, inklusive dessen, was ich verworfen habe, und warum.
Neueste oben.

---

## Vorlage

```markdown
## D<N>: <was ich gewählt habe> statt <was ich verworfen habe> (JJJJ-MM-TT)

**Kontext:** die Situation, die eine Entscheidung erzwungen hat.

**Entscheidung:** was ich gewählt habe, in einem Satz.

**Verworfen:** die Alternative(n), und warum nicht.

**Konsequenzen:** was es kostet und was es später einfacher macht.
```

---

## D8: Kafka mit einem Node im KRaft-Modus für die lokale Entwicklung (2026-11-26)

**Kontext:** Phase 1 beginnt den eventgetriebenen Teil. Order wird `order-created` veröffentlichen, und die anderen
Services werden Events konsumieren (D4). Dafür brauche ich einen Kafka-Broker, der lokal neben Postgres läuft, mit
einem Befehl startet und seine Daten über Neustarts hinweg behält.

**Entscheidung:** ein `apache/kafka`-Container in `docker-compose.yml`, im KRaft-Modus (derselbe Prozess ist Broker
und Controller). Die Daten liegen in einem Named Volume (`KAFKA_LOG_DIRS`). Topics werden nicht automatisch angelegt;
die Services legen sie bewusst selbst an. Container verbinden sich mit `kafka:29092`, mein Laptop mit `localhost:9092`.

**Verworfen:**
- ZooKeeper-Modus: ein zusätzlicher Container, und er ist in Kafka 4 entfernt. KRaft ist der einzige Modus für die Zukunft.
- Ein Managed Service (AWS MSK, Confluent Cloud) für die Entwicklung: kostet Geld, braucht Internet und versteckt
  genau die Konfiguration, die ich verstehen will.
- Automatisch angelegte Topics: Ein Tippfehler legt still ein neues Topic an, und die Events verschwinden darin.

**Konsequenzen:**
- Ein Broker heißt keine Replikation: Geht die Festplatte des Containers verloren, sind die Events weg, und es gibt
  kein Failover. Für einen Laptop in Ordnung, für Produktion nie.
- Produktion bräuchte mindestens 3 Broker, Replikationsfaktor 3 und `min.insync.replicas=2`, damit ein Broker
  ausfallen kann, ohne bestätigte Schreibvorgänge zu verlieren.
- Auf Kubernetes werde ich das StatefulSet einmal von Hand schreiben, um es zu verstehen. In einer echten Firma würde
  ein Operator (Strimzi) oder ein Managed Service Kafka stattdessen betreiben.

## D7: Optimistic Locking statt keinem Lock oder Pessimistic Locking (2026-11-26)

**Kontext:** Mit Bestellstatus (War Story #15) können zwei Requests dieselbe Bestellung gleichzeitig ändern. Ohne
Schutz überschreibt das letzte Speichern still das erste, und die Bestellung landet im falschen Zustand.

**Entscheidung:** Optimistic Locking mit JPA `@Version`. Jedes Update prüft, ob die Version noch die gelesene ist
(`UPDATE ... WHERE version = ?`). Hat jemand anderes zuerst gespeichert, wird das Update abgelehnt, und der Client
bekommt `409`.

**Verworfen:**
- Kein Lock: Das zweite Speichern überschreibt still das erste (Lost Update). Niemand bekommt einen Fehler.
- Pessimistic Lock (`SELECT ... FOR UPDATE`): Andere Requests warten, bis der erste fertig ist. Jeder Request zahlt
  diesen Preis, aber dass zwei Leute im selben Moment dieselbe Bestellung ändern, ist selten.

**Konsequenzen:**
- Es kostet eine zusätzliche Spalte (`version`, Migration `V4`). Ein Client kann manchmal `409` bekommen und muss neu
  laden und es nochmal versuchen.
- Offene Frage für Phase 2: Soll das Geld beim Bestellen eingezogen oder nur autorisiert und erst bei der Lieferung
  eingezogen (Capture) werden? Davon hängt ab, was das Stornieren einer `CONFIRMED`-Bestellung bedeutet: eine
  Erstattung oder nur das Freigeben der Autorisierung.

## D6: Zahlungsstatus UNKNOWN mit Reconciliation statt Timeout als Fehlschlag (2026-10-07)

**Kontext:** Der Payment-Service ruft einen externen Zahlungsanbieter auf. Wenn dieser Aufruf in einen Timeout läuft,
weiß ich nicht, was passiert ist: Vielleicht hat der Anbieter den Request nie bekommen, vielleicht hat er den Kunden
belastet, und nur die Antwort ging verloren.

**Entscheidung:** Ein Timeout setzt die Zahlung auf `UNKNOWN`. Ein Reconciliation-Job im Payment-Service wiederholt
den Aufruf mit demselben Idempotency Key, bis er eine echte Antwort bekommt. Gibt es nach einer Frist immer noch
keine Antwort, wird die Bestellung storniert und die Zahlung erstattet. Das Endergebnis wird wie jedes andere Event
über die Outbox veröffentlicht.

**Verworfen:**
- Timeout als Fehlschlag: Hat der Anbieter doch abgebucht, storniere ich die Bestellung und behalte das Geld des Kunden.
- Timeout als Erfolg: Hat der Anbieter nicht abgebucht, liefere ich eine Bestellung aus, die niemand bezahlt hat.

**Konsequenzen:** Es kostet einen dritten Zahlungsstatus, einen Hintergrundjob und eine Frist, die gewählt werden
muss. Derselbe Idempotency Key macht die Wiederholung sicher: Der Anbieter sieht ein Duplikat, keine zweite
Abbuchung. Manche Bestellungen werden später bestätigt, aber das Geld stimmt immer (Integrität vor Aktualität,
DDIA Kap. 12).

## D5: Debezium (CDC) statt Polling der Outbox-Tabelle (2026-10-07)

**Kontext:** Mit der Outbox (D3) liegen Events in einer Tabelle in der Datenbank jedes Service. Irgendetwas muss sie
von dort nach Kafka bringen.

**Entscheidung:** Debezium liest das Datenbank-Log (Postgres-WAL) aller drei Datenbanken und veröffentlicht die neuen
Outbox-Zeilen in Kafka.

**Verworfen:** ein Polling-Publisher in jedem Service (`SELECT ... WHERE published = false` alle paar Sekunden). Das
ist einfacher, belastet aber die Datenbank, fügt eine Verzögerung in Höhe des Poll-Intervalls hinzu, und jeder
Service braucht denselben Publishing-Code.

**Konsequenzen:** Es kostet eine weitere Komponente, die betrieben und gelernt werden muss (Debezium auf Kafka
Connect, Logical Replication in Postgres). Dafür werden die Services einfacher: Sie schreiben nur Zeilen und reden
zum Veröffentlichen nicht mit Kafka. Debezium weiß nicht, wer die Events konsumiert; die Consumer holen sie sich
selbst aus Kafka.

## D4: Choreografie statt Orchestrierung (2026-10-07)

**Kontext:** Eine Bestellung durchläuft mehrere Services: Bestand reservieren, Zahlung einziehen, bestätigen,
benachrichtigen. Irgendetwas muss entscheiden, welcher Schritt als Nächstes kommt.

**Entscheidung:** Choreografie. Jeder Service hört auf das Event des vorherigen Schritts und veröffentlicht sein eigenes:
- Inventory hört auf `order-created`, veröffentlicht `stock-reserved` oder `stock-rejected`
- Payment hört auf `stock-reserved`, veröffentlicht `payment-completed` oder `payment-failed`
- Order hört auf `stock-rejected` / `payment-completed` / `payment-failed`, veröffentlicht `order-confirmed` / `order-cancelled`
- Notification hört auf `order-confirmed` / `order-cancelled`

Bei `payment-failed` gibt Inventory den Bestand frei, und Order setzt die Bestellung auf `CANCELLED`.
Bei `stock-rejected` setzt Order die Bestellung auf `CANCELLED`, und Payment wird nie aufgerufen, also gibt es nichts
zu erstatten.

**Verworfen:** Orchestrierung, bei der ein zentraler Service jedem Service sagt, was er tun soll. Der Ablauf wäre an
einer Stelle leichter zu lesen, aber dieser Service muss jeden anderen Service kennen und wird zu einem zentralen
Punkt, durch den jede Änderung muss.

**Konsequenzen:** Kein Service kennt den ganzen Ablauf, also ist schwerer zu sehen, wo eine Bestellung hängt. Ich
brauche das Sequenzdiagramm ([Architektur](architecture.md)) und gutes Logging, um eine Bestellung zu verfolgen. Ein
neuer Schritt bedeutet einen neuen Listener statt einer Änderung an einem Koordinator. Offene Frage: Inventory könnte
auf `order-cancelled` statt auf `payment-failed` hören.

## D3: Transactional Outbox statt Dual Write (2026-10-07)

**Kontext:** Nach D2 muss ein Service seine Daten speichern und den anderen Services davon erzählen. Das Speichern in
der Datenbank und das Senden an Kafka sind zwei verschiedene Systeme, also gibt es keine gemeinsame Transaktion über
beide.

**Entscheidung:** Jeder Service nutzt die Outbox: In derselben Datenbanktransaktion schreibt er seine Daten und eine
Event-Zeile in eine `outbox`-Tabelle. Debezium (D5) veröffentlicht diese Zeile in Kafka.

**Verworfen:** Dual Write (in die DB speichern, dann an Kafka senden). Stürzt die App zwischen beidem ab, existiert
die Bestellung, aber kein Event wird gesendet, oder das Event wird gesendet, aber die Bestellung wurde
zurückgerollt. Nichts wiederholt es, und das System bleibt still im falschen Zustand.

**Konsequenzen:** Es kostet eine zusätzliche Tabelle pro Service und ein weiteres bewegliches Teil. Die Zustellung
wird At-least-once, ein Event kann also zweimal ankommen: Jeder Consumer muss idempotent sein (dasselbe Event zweimal
zu verarbeiten hat dieselbe Wirkung wie einmal). Im Gegenzug wird ein Event genau dann veröffentlicht, wenn die Daten
gespeichert wurden.

## D2: Database per Service statt einer gemeinsamen Datenbank (2026-10-07)

**Kontext:** Die Aufteilung in Order-, Payment-, Inventory- und Notification-Service war schon geplant, aber nicht im
Detail. Beim detaillierten Zeichnen der Zielarchitektur (C4 Level 2) habe ich gemerkt, dass es besser ist, auch die
Datenbank aufzuteilen. Teilen sich Services Tabellen, kann eine Schemaänderung in einem Service einen anderen kaputt
machen, und sie können nicht unabhängig voneinander geändert, deployt oder skaliert werden.

**Entscheidung:** Jeder Service besitzt seine eigene Datenbank (Orders DB, Payments DB, Inventory DB). Kein Service
liest die Tabellen eines anderen; sie kommunizieren nur über Events.

**Verworfen:** eine gemeinsame Datenbank. Für den Anfang ist sie einfacher (Joins, eine Transaktion für alles), aber
jeder Service würde vom Schema jedes anderen Service abhängen. Ehrliche Anmerkung: Lokal betreibe ich ein Postgres
mit drei Datenbanken, die Hardware ist also immer noch ein Single Point of Failure. Bei der Aufteilung geht es um den
Besitz der Daten, nicht um die Maschine.

**Konsequenzen:** Ich verliere zwei Dinge, die eine gemeinsame Datenbank gratis mitbringt:
- keine SQL-Joins über Services hinweg (Bestellungen + Bestand in einer Abfrage)
- keine gemeinsame Transaktion über Services hinweg (Bestand reservieren UND Zahlung einziehen, alles oder nichts)

Wegen dieses Verlusts brauche ich stattdessen die Outbox (D3) und eine Saga mit kompensierenden Schritten (D4). Es
macht es später einfacher, das Schema eines Service zu ändern, ohne die anderen anzufassen.

## D1: PostgreSQL statt MySQL (2026-09-27)

**Kontext:** Das Projekt hat nur einen Service, die Datenbank enthält keine Daten, die es wert wären, behalten zu
werden, und es gibt noch keine Migrationen. Jeder neue Service und jede Migration macht einen Datenbankwechsel teurer,
also war das der richtige Moment für die Entscheidung.

**Entscheidung:** PostgreSQL für den Order-Service nutzen, in docker-compose und in Kubernetes (als StatefulSet mit
einem persistenten Volume).

**Verworfen:** MySQL. Es hat funktioniert, aber:
- Wenn eine Schemaänderung auf halbem Weg fehlschlägt, kann Postgres sie komplett zurückrollen, MySQL nicht. Das wird
  wichtig, sobald ich Flyway-Migrationen hinzufüge.
- Die meisten Backend-Stellenanzeigen, die ich sehe, verlangen Postgres.

**Danach gemessen:** Ein Postgres im Leerlauf braucht ~42Mi gegenüber ~510Mi bei MySQL im Leerlauf, beide mit fast
keinen Daten (kein Benchmark). Der Pod braucht also ein viel kleineres Memory-Limit (256Mi statt 1024Mi).

**Konsequenzen:** Es hat mich gekostet: einen neuen Treiber in der pom, eine neue JDBC-URL, andere Namen für die
Umgebungsvariablen (`POSTGRES_*`) und einen neuen docker-compose-Service. Später einfacher wird: Flyway-Migrationen
hinzufügen.
