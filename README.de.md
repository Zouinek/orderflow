# OrderFlow

🇬🇧 [English](README.md) · 🇩🇪 Deutsch

[![CI](https://github.com/Zouinek/orderflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Zouinek/orderflow/actions/workflows/ci.yml)

**Eine eventgetriebene Bestell- und Zahlungsplattform, die absichtlich kaputt gemacht wird.**

> **Die Invariante, die dieses Projekt verteidigt:**
> Bei jedem einzelnen Ausfall (Pod-Kill, Ausfall eines Kafka-Brokers, Netzwerkfehler, laufendes Deployment)
> **geht keine angenommene Bestellung verloren, und keine Zahlung wird zweimal ausgeführt.**

Die meisten Demo-Projekte zeigen ein System, das funktioniert. Dieses hier zeigt ein System, das *ausfällt*, und wird
dann so lange repariert, bis es nicht mehr ausfällt. Jeder Fehler wird auf Kommando reproduziert und als War Story
aufgeschrieben.

---

## Status

🚧 **Phase 0: Grundlagen.** In Arbeit, öffentlich entwickelt.

| | |
|---|---|
| ✅ Fertig | Order-Service (REST + Postgres), containerisiert, läuft auf Kubernetes (kind) mit externer Konfiguration, Health Probes (Liveness, Readiness, Startup), Ressourcenlimits, sauberen Rolling Updates (preStop + Grace Period), Postgres mit persistentem Speicher (StatefulSet + PVC), Break-Things-Lab (4 von 5 Szenarien) |
| ✅ Fertig | Zielarchitektur entworfen: C4-Container, Saga-Sequenz mit Fehlerpfaden, [Entscheidungen](docs/de/decisions.md) D1 bis D6 |
| ✅ Fertig | Integrationstest gegen ein echtes Postgres (Testcontainers), bei jedem Push von der GitHub-Actions-CI ausgeführt. [Kubernetes-Deployment-Diagramm](docs/de/architecture.md#deployment-kind) |
| 🔜 Als Nächstes | Kafka: zuerst die Konzepte, dann Kafka in Docker, dann der erste Producer und Consumer |
| 📋 Geplant | Payment-, Inventory- und Notification-Service, Transactional Outbox + CDC (Debezium), Saga mit Kompensation, idempotente Consumer, DLQs, Observability, Chaos-Tests |

Roadmap: Phase 0 Grundlagen → Phase 1 es *falsch* bauen (Dual Write, doppelte Abbuchungen) →
Phase 2 Korrektheit (Outbox, Idempotenz, Saga) → Phase 3 Produktionsreife (Tracing, SLOs, Chaos) → Phase 4 Release.

Nebenprojekt: **von kind zu AWS.** Dieselben Manifeste für einen Tag auf EKS deployen (Image in ECR, IAM für Pulls,
EBS-Volume für Postgres, LoadBalancer-Service), aufschreiben, was sich ändern musste, und danach alles wieder abbauen.

Nebenprojekt: **Bestellungen aus Freitext.** Ein Endpoint `POST /orders/parse` nimmt einen Satz wie „2x black hoodie
size M to Braunschweig" und macht daraus mit Spring AI (lokales Modell über Ollama) eine strukturierte Bestellung.
Das LLM wird wie jede andere unzuverlässige Abhängigkeit behandelt: Seine Ausgabe wird validiert, bevor daraus eine
Bestellung wird. Ungültige oder erfundene Ausgaben werden mit einer klaren Fehlermeldung abgelehnt, und die Tests
mocken das Modell, damit die CI keinen API-Key braucht.

---

## Zielarchitektur

Gesamtansicht (Container + Saga-Sequenz mit allen Fehlerpfaden): [docs/de/architecture.md](docs/de/architecture.md).

![OrderFlow-Containerdiagramm](docs/img/orderflow-app-diagram.png)

[Interaktive Version in IcePanel](https://s.icepanel.io/qjQk3YauZVn2JL/LMt1)

Die Abwicklung einer Bestellung ist eine **choreografierte Saga**: `order-created → stock-reserved → payment-completed → order-confirmed`.
Wenn die Zahlung fehlschlägt, gibt Inventory den Bestand wieder frei, und die Bestellung wird storniert. Wenn kein
Bestand da ist, wird die Bestellung storniert, und Payment wird nie aufgerufen.

*Heute existieren nur der Order-Service und seine Datenbank. Alles andere ist das Ziel.*

---

## Stack

Java 25 · Spring Boot 4 · Postgres · Docker · Kubernetes (kind) · Maven Multi-Module. Kafka, Debezium,
Prometheus/Grafana und OpenTelemetry kommen in späteren Phasen dazu.

## Aufbau des Repositorys

```
orderflow/
├── pom.xml                 # Parent / Aggregator
├── services/
│   └── order/              # Order-Service (REST-API + Zustandsautomat der Bestellung)
├── k8s/                    # Kubernetes-Manifeste
│   ├── postgres/
│   │   ├── pg-statefulset.yaml
│   │   └── pg-service.yaml
│   ├── configmap.yaml
│   ├── secret.yaml.example # nach secret.yaml kopieren und ausfüllen
│   ├── deployment.yaml
│   └── service.yaml
├── Dockerfile
└── docker-compose.yml      # lokaler Start: App + Postgres
```

---

## Starten

### Lokal (Docker Compose)

```bash
docker compose up --build
curl http://localhost:8080/actuator/health
```

### Auf Kubernetes (kind)

```bash
# 1. Cluster + Image
kind create cluster --name orderflow
docker build -t orderflow-api:local .
kind load docker-image orderflow-api:local --name orderflow

# 2. Konfiguration (das echte Secret ist in .gitignore)
cp k8s/secret.yaml.example k8s/secret.yaml   # dann die Werte eintragen
kubectl apply -R -f k8s/

# 3. Aufrufen
kubectl port-forward svc/orderflow-api 8080:80
curl http://localhost:8080/actuator/health    # {"status":"UP"}
```

### Aus dem Quellcode bauen

```bash
./mvnw clean package                      # alle Module
./mvnw spring-boot:run -pl services/order # Order-Service starten
```

---

## Warum es dieses Projekt gibt

Produktionsvorfälle entstehen selten, weil eine einzelne Komponente ausfällt. Sie entstehen durch das Zusammenspiel
von Komponenten bei teilweisen Ausfällen. Dieses Projekt ist eine bewusste Übung darin, genau dieses Zusammenspiel
auszulösen, zu diagnostizieren und richtig zu beheben: Dual Writes, Duplikate durch At-least-once, Poison Messages,
Consumer-Rebalances, Broker-Ausfall, ein Pod, der mitten in einer Transaktion stirbt, OOMKills, falsch konfigurierte
Probes.

Jedes davon wird absichtlich ausgelöst, behoben und aufgeschrieben.

## Öffentlich lernen

- [War Stories](docs/de/war-stories.md): was kaputtging, warum, und wie ich es behoben habe.
- [Entscheidungen](docs/de/decisions.md): was ich gewählt habe, was ich verworfen habe, und warum.
- [Architektur](docs/de/architecture.md): das Zieldesign als C4-Container und die Saga-Sequenz.
