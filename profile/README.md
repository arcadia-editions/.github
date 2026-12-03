# Arcadia Editions

> [!TIP]
> **Agentic software engineering, a live example.** Arcadia Editions was built using **only the models as specs** for the agents: ~1k lines of ZDL + ZFL drive four implementations of the same domain.
> Start with the deck **[When Code Is Cheap](https://arcadia-editions.github.io/arcadia-editions-slides/when-code-is-cheap/)**, then see [Models and implementations](#models-and-implementations).

> [!TIP]
> **Run the microservices.** Check out [arcadia-editions-microservices-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose): the five Place Order flow microservices with PostgreSQL, Kafka and Schema Registry.
>
> ```bash
> git clone https://github.com/arcadia-editions/arcadia-editions-microservices-compose.git
> cd arcadia-editions-microservices-compose
> ./checkout.sh            # clones every service next to this repo (or pulls if already there); ./checkout.sh <branch>
> ./build-images.sh        # mvn -DskipTests spring-boot:build-image in each one; ./build-images.sh <service> for one
> docker compose up -d
> ```

Arcadia Editions is a fictional specialty retailer for board game enthusiasts and tabletop collectors. They curate and sell limited edition board games, premium collector sets, and exclusive collaborations with independent game designers and illustrators.

They operate physical stores in Barcelona, Amsterdam, Tokyo, and Austin. Each store is part shop, part community play space. Online they serve a global tribe of collectors who follow drops, join waitlists, and pre-order months in advance.

Scarcity is intentional. Arcadia Editions does not restock. When a limited edition sells out, it is gone.

**Arcadia Editions is not a real company.** It was created as a showcase for the [ZenWave Platform](https://zenwave360.io), a set of tools for designing, generating, and governing event-driven architectures using AsyncAPI, Kafka, and Spring Boot.

The architecture of Arcadia Editions is documented as a series of blog posts at [ivangsa.com](https://ivangsa.com). Technical deep-dives live at [zenwave360.io](https://zenwave360.io).

[![Event Storming: events, commands, policies and hotspots of the Place Order flow](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-events-commands-policies-hotspots.jpg?raw=true)](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-events-commands-policies-hotspots.jpg)

---

## What you will find here

This organization contains the full backend architecture of Arcadia Editions, modeled domain-first using the ZenWave Platform toolchain.

- **[arcadia-editions-architecture](https://github.com/arcadia-editions/arcadia-editions-architecture)**: The architecture world model — `zenwave-architecture.yml`, the master manifest indexing every domain, service and contract, plus cross-domain business flows (ZFL), architecture decision records, and the published Maven packages built from those artifacts. Start here.
- **[api-product-workflows](https://github.com/arcadia-editions/api-product-workflows)**: The reusable GitHub Actions workflows every `*-api` repository calls into for CI validation, artifact releases, and Kafka/Schema Registry provisioning via Terraform — generated straight from each repo's AsyncAPI contracts.
  - [Run Kafka provisioning on your laptop](https://github.com/arcadia-editions/api-product-workflows/blob/main/docs/run-kafka-provisioning-locally.md): generate Terraform from the AsyncAPI contracts of `orders-checkout-api`, plan and apply topics, schemas and ACLs on Confluent Cloud from your own machine, then change a contract and see how the plan changes.
- **[api-contract-commons](https://github.com/arcadia-editions/api-contract-commons)**: Master YAML files for reusable OpenAPI and AsyncAPI sections, including environment servers, common headers, security schemes, protocol bindings, and message traits.
- **[arcadia-event-catalog](https://github.com/arcadia-editions/arcadia-event-catalog)**: The generated EventCatalog site, built from the architecture manifest and published at [arcadia-editions.github.io/arcadia-event-catalog](https://arcadia-editions.github.io/arcadia-event-catalog/).
- **[arcadia-editions-slides](https://github.com/arcadia-editions/arcadia-editions-slides)**: Slidev decks of the talks about Arcadia Editions and the ZenWave Platform. See [Talks](#talks).
- **`{domain}-{service}-api`**: AsyncAPI and OpenAPI specs with ZDL domain models. The source of truth for every service contract, built and released through `api-product-workflows`. See [The domain](#the-domain) for the full list.
- **`{domain}-{service}-service-java`**: Spring Boot microservices generated from the API specs and completed by agents. See [Implementations](#implementations).
- **[arcadia-editions-microservices-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose)**: docker-compose that runs the five microservices with PostgreSQL, Kafka and Schema Registry.


---

## The Place Order flow

The flow was discovered through Event Storming. Click an image to see it full size.

| Events, commands, policies and hotspots | Systems |
|---|---|
| [![Event Storming: events, commands, policies and hotspots of the Place Order flow](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-events-commands-policies-hotspots.jpg?raw=true)](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-events-commands-policies-hotspots.jpg) | [![Event Storming: systems of the Place Order flow](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-systems.png?raw=true)](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow/eventstorming-systems.png) |

The architecture repository models cross-domain business flows in ZFL. The most complete one is [`place-order-flow.zfl`](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow.zfl), the lifecycle of an order during a limited edition drop. It involves five services: **Orders Checkout**, **Catalog Inventory**, **Payments Processing**, **Fulfillment Shipping** and **Notifications Consumer**.

The flow has several alternative paths: stock unavailable, payment declined, payment retries, fulfillment failure, reservation expiry. Every failure path ends in compensation: the payment authorization is voided, the stock goes back to the pool, and the order is cancelled.

The happy path:

- The customer starts the checkout (`StartOrderCheckout`).
- Orders Checkout asks Catalog Inventory to reserve the stock.
- If the reservation succeeds, the order is created in status `CREATED` and the `OrderCreated` domain event is emitted.
- `OrderCreated` starts the payment authorization in Payments Processing, which places a hold on the customer's funds without moving money.
- When the payment is authorized (`PaymentAuthorized`), the order is confirmed, the stock reservation is confirmed, and `OrderConfirmed` is emitted.
- `OrderConfirmed` starts the fulfillment in Fulfillment Shipping.
- When the fulfillment is scheduled (`FulfillmentScheduled`), Payments Processing captures the payment (`PaymentCaptured`). Money moves only at this point.
- Notifications Consumer sends the order confirmation to the customer (`OrderConfirmationSent`).

Stock is reserved before payment because, in a scarcity-driven drop, inventory is the binding constraint: hold the item first, charge second.

---

## The domain

Six bounded contexts, discovered through Event Storming and modeled in ZDL. Each one has its API defined; five are implemented as microservices.

| Context | Responsibility | API | Service |
|---|---|---|---|
| Catalog & Inventory | Products and drops | [`catalog-products-api`](https://github.com/arcadia-editions/catalog-products-api) | Modulith only |
| Catalog & Inventory | Stock, scarcity enforcement | [`catalog-inventory-api`](https://github.com/arcadia-editions/catalog-inventory-api) | [`catalog-inventory-service-java`](https://github.com/arcadia-editions/catalog-inventory-service-java) |
| Orders | Cart, checkout, order lifecycle | [`orders-checkout-api`](https://github.com/arcadia-editions/orders-checkout-api) | [`orders-checkout-service-java`](https://github.com/arcadia-editions/orders-checkout-service-java) |
| Payments | Authorization, capture, refunds | [`payments-processing-api`](https://github.com/arcadia-editions/payments-processing-api) | [`payments-processing-service-java`](https://github.com/arcadia-editions/payments-processing-service-java) |
| Fulfillment | Picking, packing, shipping, delivery | [`fulfillment-shipping-api`](https://github.com/arcadia-editions/fulfillment-shipping-api) | [`fulfillment-shipping-service-java`](https://github.com/arcadia-editions/fulfillment-shipping-service-java) |
| Notifications | Email, SMS, push — reacting to everything else | [`notifications-consumer-api`](https://github.com/arcadia-editions/notifications-consumer-api) | [`notifications-consumer-service-java`](https://github.com/arcadia-editions/notifications-consumer-service-java) |

The whole domain is also implemented in the three [modulith](#implementations) services.

## Why this domain

It is an e-commerce: easy to understand, small enough to implement end to end, and complex enough to be worth building as an event-driven application.

What makes it realistic is the Place Order flow. It mixes synchronous calls with event-driven choreography. Orders Checkout calls Catalog Inventory directly to reserve the stock, and only then does the distributed, event-driven process start. The payment is authorized once the stock is guaranteed, but it is not captured until the shipment is ready to leave the warehouse. When a step fails, the earlier steps are compensated.

---

## Models and implementations

The models are the only spec the agents got. Every implementation below is generated from them with the ZenWave SDK and completed with the zenwave-sdd agent skills.

| | LOC | NCLOC | Tokens (est.) | APIs | Microservice |
|---|---:|---:|---:|---|---|
| **[place-order-flow.zfl](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/business-flows/place-order-flow.zfl)** | 346 | 178 | ~3.5k | [arcadia-editions-architecture](https://github.com/arcadia-editions/arcadia-editions-architecture) | all |
| [orders-checkout.zdl](https://github.com/arcadia-editions/orders-checkout-api/blob/main/domain-model.zdl) | 184 | 149 | ~1.5k | [orders-checkout-api](https://github.com/arcadia-editions/orders-checkout-api) | [orders-checkout-service-java](https://github.com/arcadia-editions/orders-checkout-service-java) |
| [catalog-inventory.zdl](https://github.com/arcadia-editions/catalog-inventory-api/blob/main/domain-model.zdl) | 263 | 193 | ~1.9k | [catalog-inventory-api](https://github.com/arcadia-editions/catalog-inventory-api) | [catalog-inventory-service-java](https://github.com/arcadia-editions/catalog-inventory-service-java) |
| [catalog-products.zdl](https://github.com/arcadia-editions/catalog-products-api/blob/main/domain-model.zdl) | 107 | 90 | ~0.7k | [catalog-products-api](https://github.com/arcadia-editions/catalog-products-api) | — (modulith only) |
| [payments-processing.zdl](https://github.com/arcadia-editions/payments-processing-api/blob/main/domain-model.zdl) | 252 | 174 | ~2.2k | [payments-processing-api](https://github.com/arcadia-editions/payments-processing-api) | [payments-processing-service-java](https://github.com/arcadia-editions/payments-processing-service-java) |
| [fulfillment-shipping.zdl](https://github.com/arcadia-editions/fulfillment-shipping-api/blob/main/domain-model.zdl) | 157 | 117 | ~1.2k | [fulfillment-shipping-api](https://github.com/arcadia-editions/fulfillment-shipping-api) | [fulfillment-shipping-service-java](https://github.com/arcadia-editions/fulfillment-shipping-service-java) |
| [notifications-consumer.zdl](https://github.com/arcadia-editions/notifications-consumer-api/blob/main/domain-model.zdl) | 145 | 116 | ~1.1k | [notifications-consumer-api](https://github.com/arcadia-editions/notifications-consumer-api) | [notifications-consumer-service-java](https://github.com/arcadia-editions/notifications-consumer-service-java) |
| **Total** | **1,454** | **1,017** | **~14k** | | |

```mermaid
flowchart LR
  M["ZFL + ZDL<br/>~1k NCLOC"]
  M --> MOD["Modular monolith"]
  M --> MS["Microservices"]
  MOD --> J["Spring Boot · Java"]
  MOD --> K["Spring Boot · Kotlin"]
  MOD --> Q["Quarkus"]
  MS --> S1["orders-checkout"]
  MS --> S2["catalog-inventory"]
  MS --> S3["payments-processing"]
  MS --> S4["fulfillment-shipping"]
  MS --> S5["notifications-consumer"]
  classDef model fill:#f5a623,stroke:#b87500,color:#000
  classDef impl fill:#4a90d9,stroke:#2c5d8f,color:#fff
  classDef svc fill:#7ed321,stroke:#4f8a10,color:#000
  class M model
  class MOD,MS,J,K,Q impl
  class S1,S2,S3,S4,S5 svc
```

### Implementations

| Implementation | Stack | Models | Code |
|---|---|---|---|
| Modulith · Java | Spring Boot, Spring Modulith | [arcadia-editions-modulith-api](https://github.com/arcadia-editions/arcadia-editions-modulith-api) | [arcadia-editions-modulith-service-java](https://github.com/arcadia-editions/arcadia-editions-modulith-service-java) |
| Modulith · Kotlin | Spring Boot, Spring Modulith | [arcadia-editions-modulith-api](https://github.com/arcadia-editions/arcadia-editions-modulith-api) | [arcadia-editions-modulith-service-kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin) |
| Modulith · Quarkus | Quarkus, CDI events | [arcadia-editions-modulith-api](https://github.com/arcadia-editions/arcadia-editions-modulith-api) | [arcadia-editions-modulith-service-quarkus](https://github.com/arcadia-editions/arcadia-editions-modulith-service-quarkus) |
| Microservices | Spring Boot, Kafka, Avro, Schema Registry | `*-api` repos ([table above](#models-and-implementations)) | five `*-service-java` repos, run with [arcadia-editions-microservices-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose) |

The moduliths implement the whole domain in one deployable, with the domain events, commands and policies of the Place Order flow. The microservices implement the same flow as independent services talking through Kafka, with topics, schemas and ACLs provisioned from their AsyncAPI contracts.

> [!TIP]
> **Don't take our word for it: analyze it with your agents.** [Analyze Arcadia Editions with your agents](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/docs/analyze-with-agents.md) gives you a clone block and a ready-to-paste prompt for each aspect: the models as specs, the three moduliths, the microservices, how the agents built them, and the platform provisioning.

### Run the microservices

Needs Git Bash, Java 25, Maven and Docker.

```bash
git clone https://github.com/arcadia-editions/arcadia-editions-microservices-compose.git
cd arcadia-editions-microservices-compose
./checkout.sh        # clone every service next to this repo
./build-images.sh    # build the docker images
docker compose up -d
```

Then [try the Place Order flow](https://github.com/arcadia-editions/arcadia-editions-microservices-compose#try-the-place-order-flow).

---

## Kafka provisioning from AsyncAPI

> [!IMPORTANT]
> 🛰️ **Open source showcase: API-Ops with AsyncAPI.** Your Kafka topics, schemas and ACLs, straight from your API contracts. Clone it, run it, change a contract and watch the plan follow.

Topics, schemas and ACLs are generated from each service's AsyncAPI contracts with [ZenWave API-Ops](https://www.zenwave360.io/zenwave-sdk/plugins/asyncapi-ops/), never written by hand. Every `*-api` repository provisions its own Kafka resources with Terraform through the reusable workflows in [api-product-workflows](https://github.com/arcadia-editions/api-product-workflows).

Try it: [Run Kafka provisioning on your laptop](https://github.com/arcadia-editions/api-product-workflows/blob/main/docs/run-kafka-provisioning-locally.md). Generate Terraform from `orders-checkout-api`, plan and apply on Confluent Cloud, then change a contract and read the new plan.

---

# Governance

> [!IMPORTANT]
> 🧭 **Open source showcase: governance for API-first, event-driven architectures.** One architecture YAML, a living EventCatalog and your editor, all in sync with your AsyncAPI contracts.

### Visibility and governance from one architecture YAML

**[`zenwave-architecture.yml`](https://github.com/arcadia-editions/arcadia-editions-architecture) indexes every domain, service, contract and business flow. Everything else reads from it:**

- **[EventCatalog](https://arcadia-editions.github.io/arcadia-event-catalog/)**: the full event landscape, generated from the manifest with the [EventCatalog generator](https://www.zenwave360.io/zenwave-sdk/plugins/event-catalog-generator/). Source in [arcadia-event-catalog](https://github.com/arcadia-editions/arcadia-event-catalog).
- **[ZenWave Platform for VS Code](https://marketplace.visualstudio.com/items?itemName=zenwave360.zenwave)**: navigate and edit the architecture YAML, ZDL and ZFL models from your editor.

---

## Guides

Hands-on guides you can run from your own machine against the public repositories.

| Guide | What you get |
|---|---|
| [Analyze Arcadia Editions with your agents](https://github.com/arcadia-editions/arcadia-editions-architecture/blob/main/docs/analyze-with-agents.md) | Clone blocks and agent prompts to analyze the models as specs, the modulith and microservice implementations, how the agents built them, and the platform provisioning. Each prompt produces a report. |
| [Run Kafka provisioning on your laptop](https://github.com/arcadia-editions/api-product-workflows/blob/main/docs/run-kafka-provisioning-locally.md) | Generate Terraform from `orders-checkout-api`'s AsyncAPI contracts, plan and apply topics, schemas and ACLs on Confluent Cloud, then change the contract and read the plan. |
| [Spring Modulith service in Java](https://github.com/arcadia-editions/arcadia-editions-modulith-service-java#readme) | A Java and Spring Boot modular monolith generated from a ZDL domain model, with OpenAPI and AsyncAPI code generated at build time, and the remaining behavior completed with the zenwave-sdd agent skills and GitHub Spec Kit. |
| [Spring Modulith service in Kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin#readme) | The same service in Kotlin and Spring Boot, from the same domain model and APIs. |
| [Quarkus modulith](https://github.com/arcadia-editions/arcadia-editions-modulith-service-quarkus#readme) | The same modulith in Quarkus, generated with the zenwave-quarkus templates. |
| [Microservices with docker-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose#readme) | The five Place Order flow microservices with PostgreSQL, Kafka and Schema Registry, and a walkthrough of the flow's events. |

---

## Talks

| Talk | Event | Slides |
|---|---|---|
| **When Code Is Cheap** | | [view](https://arcadia-editions.github.io/arcadia-editions-slides/when-code-is-cheap/) · [source](https://github.com/arcadia-editions/arcadia-editions-slides/tree/main/talks/when-code-is-cheap) |
| Software Engineering in 2026: Spec Driven Development | Juego con Sentido, 24 November 2026 | [view](https://arcadia-editions.github.io/arcadia-editions-slides/2026-11-24-juego-con-sentido/) · [source](https://github.com/arcadia-editions/arcadia-editions-slides/tree/main/talks/2026-11-24-juego-con-sentido) |
| Software Engineering in 2026: Spec-Driven Development with Domain-Driven Design as code | Coruña JUG, 19 November 2026 | [view](https://arcadia-editions.github.io/arcadia-editions-slides/2026-11-19-coruna-jug/) · [source](https://github.com/arcadia-editions/arcadia-editions-slides/tree/main/talks/2026-11-19-coruna-jug) |

---

## The ZenWave Platform

ZenWave is an open-source platform for designing, developing and governing event-driven architectures.

- **[ZDL](https://www.zenwave360.io/docs/event-driven-design/zenwave-domain-language/)**: domain modeling language for bounded contexts, aggregates, services and domain events
- **[ZFL](https://www.zenwave360.io/docs/event-driven-design/zenwave-flow-language/)**: flow modeling language for capturing Event Storming findings
- **[ZenWave SDK](https://www.zenwave360.io/docs/zenwave-sdk/)**: CLI toolkit that generates multiple software artifacts from domain models and APIs, including complete Spring Boot applications
- **[ZenWave API-Ops](https://www.zenwave360.io/zenwave-sdk/plugins/asyncapi-ops/)**: AsyncAPI to Terraform generator for keeping your APIs and infrastructure in sync
- **[EventCatalog generator](https://www.zenwave360.io/zenwave-sdk/plugins/event-catalog-generator/)**: publishes the full event landscape for visibility — see it live at [arcadia-editions.github.io/arcadia-event-catalog](https://arcadia-editions.github.io/arcadia-event-catalog/)

Learn more at [zenwave360.io](https://zenwave360.io) and [github.com/ZenWave360](https://github.com/ZenWave360).

---

*Built by [Iván García Sainz-Aja](https://www.linkedin.com/in/ivangarciasainzaja/) - ZenWave founder, AsyncAPI Ambassador and TSC member.*
