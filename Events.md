# Introduction: Why Use Events?

Event-driven architecture (EDA) is a design pattern that enables decoupled, scalable, and flexible systems. Events represent state changes in the system and are used to trigger actions across services asynchronously. By using events, systems can react to changes without direct dependencies on other services, promoting autonomy and resiliency. This allows components to evolve independently and facilitates real-time data processing. Events like ItemAddedToCartEvent and OrderSubmittedEvent enable systems to trigger downstream processes, such as updating inventory, processing payments, or tracking customer activity.
Event Structure

To ensure consistency and interoperability, events in the Industry Toolkit follow a standard structure. The required fields define the essential properties of each event, regardless of its type, allowing downstream systems to process them uniformly.

## Required Fields for Event Classes

| Field        | Type     | Description                                                             | Example                                    |
|--------------|----------|-------------------------------------------------------------------------|--------------------------------------------|
| `eventType`  | `string` | The type of the event (e.g., `ItemAddedToCart`, `OrderSubmitted`).       | `"ItemAddedToCart"`                        |
| `version`    | `integer`| The version of the event schema.                                         | `1`                                        |
| `eventId`    | `string` | A unique identifier for the event, always a UUID.                        | `"8bdf761e-1c84-4e31-bbea-59321c1f1292"`   |
| `timestamp`  | `string` | The time the event occurred in ISO 8601 format.                          | `"2024-10-08T12:45:30Z"`                   |
| `sender`     | `string` | The system or service that emitted the event.                            | `"cart-service"`                           |

## Example Event - ItemAddedToCartEvent
This event inherits the following required fields from the `EventBase` schema defined in [event-base.openapi.yaml](https://raw.githubusercontent.com/aws-samples/industry-reference-models/refs/heads/main/domains/retail/models/product-catalog/model/product-catalog.openapi.yaml):

- **eventType**
- **version**
- **eventId**
- **timestamp**
- **sender**

### Event JSON

```json
{
  "eventType": "ItemAddedToCart",
  "version": 1,
  "eventId": "8bdf761e-1c84-4e31-bbea-59321c1f1292",
  "timestamp": "2024-10-08T12:45:30Z",
  "sender": "cart-service",
  "customerId": "1234567890",
  "cartId": "abcdefg12345",
  "items": [
    {
      "productId": "9876543210",
      "name": "Wireless Mouse",
      "quantity": 1,
      "price": {
        "currency": "USD",
        "amount": 25.99
      }
    }
  ],
  "totalPrice": {
    "currency": "USD",
    "amount": 25.99
  }
}