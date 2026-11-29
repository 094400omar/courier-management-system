# Courier Management System

I designed the software architecture and diagrams for a courier service as part of a software design project. My work covered how a package moves through delivery, how users track it, and who is responsible for each handoff.

The diagrams below are portfolio illustrations based on that scope. They use a sample delivery to explain how the design fits together.

## User roles and handoffs

| Role in the example | Decision or action | Information needed |
| --- | --- | --- |
| Sender | Requests a pickup and follows the shipment | Pickup details, destination, tracking reference |
| Dispatcher | Assigns a courier and coordinates another attempt if necessary | Open shipments, current assignments, last delivery outcome |
| Courier | Collects the package and records what happened at delivery | Assigned shipment, destination, delivery instructions |
| Recipient | Checks progress and receives the package | Tracking reference and latest delivery status |

## Logical architecture

The model organizes the system around three responsibilities. **Shipment management** identifies the package and its destination. **Dispatch** connects the shipment to the courier responsible for its next movement. **Tracking** records what happened over time. Keeping a tracking event tied to the shipment lets a reader follow the same package even if its courier changes.

```mermaid
flowchart TD
    Sender["Sender"] -->|Requests pickup| Shipment["Shipment management"]
    Shipment -->|Shipment ready to assign| Dispatch["Dispatch"]
    Dispatcher["Dispatcher"] -->|Assigns courier| Dispatch
    Dispatch -->|Delivery assignment| Courier["Courier"]
    Courier -->|Records pickup or delivery outcome| Tracking["Tracking history"]
    Shipment -->|Registers tracking reference| Tracking
    Tracking -->|Shipment progress| View["Sender and recipient tracking view"]
```

## Delivery workflow

A delivery attempt can end with the package still in the courier's possession. In this example, an unsuccessful attempt stays in the tracking history while dispatch arranges the next attempt.

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> Assigned : Dispatcher assigns a courier
    Assigned --> Collected : Courier confirms pickup
    Collected --> OutForDelivery : Delivery run begins
    OutForDelivery --> Delivered : Recipient receives package
    OutForDelivery --> Attempted : Handoff unsuccessful
    Attempted --> OutForDelivery : Next attempt begins
    Delivered --> [*]
```

## Tracking example

| Time | Shipment event | What the record tells the reader |
| --- | --- | --- |
| 09:10 | Package collected | The courier has taken possession. |
| 11:35 | Delivery attempted | The recipient was unavailable. Dispatch can arrange another attempt. |
| 15:05 | Out for delivery | A new attempt has started under the same tracking reference. |
| 15:40 | Delivered | The handoff succeeded. The earlier attempt remains visible. |

A single “Delivered” label answers the recipient's immediate question. The event history also answers the dispatcher's follow-up question: why did this shipment require two visits? A shipment reference, an event time, an outcome, and the responsible actor are enough to explain this example without prescribing a database or programming language.
