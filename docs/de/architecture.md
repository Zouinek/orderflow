# 🏗️ Architektur

🇬🇧 [English](../architecture.md) · 🇩🇪 Deutsch

Die **Ziel**architektur von OrderFlow. Heute existieren nur der Order-Service und seine Datenbank.
Warum sie so aussieht: siehe [Entscheidungen](decisions.md) D2 bis D6.

---

## Container (C4 Level 2)

Das Gesamtbild, gezeichnet in IcePanel ([interaktive Version öffnen](https://s.icepanel.io/qjQk3YauZVn2JL/LMt1): zoomen, Objekte anklicken, den Ablauf Schritt für Schritt durchgehen):

![OrderFlow-Containerdiagramm](../img/orderflow-app-diagram.png)

Jeder Service besitzt seine eigene Datenbank (D2) und schreibt eine Outbox-Zeile in derselben Transaktion wie seine
Daten (D3). Debezium liest das Datenbank-Log (WAL) und veröffentlicht die Outbox-Zeilen in Kafka (D5). Kein Service
schreibt direkt in Kafka. Die Consumer holen sich die Events selbst aus Kafka; Debezium weiß nicht, wer die Events liest.

---

## Order-Saga (Sequenz)

In welcher Reihenfolge. Ein Diagramm, drei Pfade: Normalfall, Zahlung fehlgeschlagen, kein Bestand.
Debezium ist weggelassen, damit es lesbar bleibt: Jeder Pfeil zu Kafka bedeutet „Outbox-Zeile, dann veröffentlicht
Debezium sie".

- `alt` / `else`: nur ein Zweig passiert (if / else)
- `par` / `and`: beide Zweige passieren, in beliebiger Reihenfolge

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Order as Order svc
    participant Kafka
    participant Inventory as Inventory svc
    participant Payment as Payment svc
    participant Provider as Zahlungsanbieter
    participant Notification as Notification svc

    Note over Order,Notification: Jedes Event wird in derselben DB-Transaktion in die Outbox des Service geschrieben, dann veröffentlicht Debezium es in Kafka

    Client->>Order: POST /orders
    Order->>Order: Bestellung CREATED speichern + Outbox order-created
    Order-->>Client: 201 Created (Status CREATED)
    Order->>Kafka: order-created
    Kafka->>Inventory: order-created

    alt Bestand verfügbar
        Inventory->>Inventory: Bestand reservieren + Outbox stock-reserved
        Inventory->>Kafka: stock-reserved
        Kafka->>Payment: stock-reserved
        Payment->>Provider: Karte belasten (Idempotency Key)
        Note over Payment,Provider: Timeout = UNKNOWN, ein Reconciliation-Job wiederholt mit demselben Key (D6)

        alt Zahlung ok
            Provider-->>Payment: Erfolg
            Payment->>Payment: COMPLETED speichern + Outbox payment-completed
            Payment->>Kafka: payment-completed
            Kafka->>Order: payment-completed
            Order->>Order: CONFIRMED setzen + Outbox order-confirmed
            Order->>Kafka: order-confirmed
            Kafka->>Notification: order-confirmed
        else Zahlung abgelehnt
            Provider-->>Payment: abgelehnt
            Payment->>Payment: FAILED speichern + Outbox payment-failed
            Payment->>Kafka: payment-failed
            par Kompensation
                Kafka->>Inventory: payment-failed
                Inventory->>Inventory: Bestand freigeben
            and
                Kafka->>Order: payment-failed
                Order->>Order: CANCELLED setzen + Outbox order-cancelled
            end
            Order->>Kafka: order-cancelled
            Kafka->>Notification: order-cancelled
        end

    else kein Bestand
        Inventory->>Inventory: Outbox stock-rejected
        Inventory->>Kafka: stock-rejected
        Kafka->>Order: stock-rejected
        Order->>Order: CANCELLED setzen + Outbox order-cancelled
        Order->>Kafka: order-cancelled
        Kafka->>Notification: order-cancelled
        Note over Payment: nie aufgerufen, keine Abbuchung, keine Erstattung
    end
```

Der Client bekommt sofort `201` mit dem Status `CREATED`; der endgültige Status (`CONFIRMED` oder `CANCELLED`) kommt
später über `GET /orders/{id}`. Diese Lücke ist Eventual Consistency.

## Deployment (kind)

Was gerade tatsächlich läuft: die Order-API und Postgres auf einem kind-Cluster mit einem Node.
Die Services, Kafka und Debezium von oben sind noch nicht deployt.

Observability (Prometheus, Grafana, OpenTelemetry) ist geplant und hier nicht dargestellt.
Wichtige Signale: Consumer-Lag pro Gruppe, noch nicht veröffentlichte Outbox-Zeilen, Saga-Timeouts.

![Kubernetes-Objekte des aktuellen Deployments auf kind](../img/k8s/orderflow-k8s-diagram.png)
