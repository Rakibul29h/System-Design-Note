# Web Application Architecture

> A practical guide to understanding common web application architecture
> styles and choosing an appropriate starting point.

## Table of Contents

1.  [Introduction](#1-introduction)
2.  [Architecture at a Glance](#2-architecture-at-a-glance)
3.  [Monolithic Architecture](#3-monolithic-architecture)
4.  [Two-Tier Architecture](#4-two-tier-architecture)
5.  [N-Tier Architecture](#5-n-tier-architecture)
6.  [Modular Monolithic
    Architecture](#6-modular-monolithic-architecture)
7.  [Microservices Architecture](#7-microservices-architecture)
8.  [Event-Driven Architecture](#8-event-driven-architecture)
9.  [Cloud-Native Architecture](#9-cloud-native-architecture)
10. [Serverless Architecture](#10-serverless-architecture)
11. [How These Architectures Relate](#11-how-these-architectures-relate)
12. [How to Choose an Architecture](#12-how-to-choose-an-architecture)
13. [Comparison Table](#13-comparison-table)
14. [A Practical Recommendation](#14-a-practical-recommendation)
15. [Further Reading](#15-further-reading)

------------------------------------------------------------------------

## 1. Introduction

Before developing a web application, it is important to decide how its
major parts will be organized, how they will communicate, and how the
application will be deployed and operated. These decisions are part of
**software architecture**.

Architecture affects:

-   How easily the application can be developed and maintained.
-   How the system handles increasing traffic.
-   How failures are isolated and recovered from.
-   How data is stored, accessed, and shared.
-   How much infrastructure and operational effort the team needs.
-   How quickly the team can deliver changes.

Common architecture styles and approaches include:

-   Monolithic
-   Two-tier
-   N-tier (multi-tier)
-   Modular monolithic
-   Microservices
-   Event-driven
-   Cloud-native
-   Serverless

**Important:** These options are not all mutually exclusive
alternatives. Some describe how code is structured, some describe how
components are deployed, and others describe how components communicate
or where they run. A system can combine several of them.

## 2. Architecture at a Glance

  -----------------------------------------------------------------------
  Style or approach                   Main concern
  ----------------------------------- -----------------------------------
  Monolithic                          Application packaged and deployed
                                      as one unit

  Two-tier                            Separation between client and
                                      server/data responsibilities

  N-tier                              Separation into multiple logical or
                                      physical tiers

  Modular monolith                    Strongly separated modules inside
                                      one deployable application

  Microservices                       Independently deployable services
                                      organized around business
                                      capabilities

  Event-driven                        Components communicate by
                                      publishing and reacting to events

  Cloud-native                        Designing and operating software to
                                      use cloud capabilities effectively

  Serverless                          Running code or services without
                                      managing the underlying servers
  -----------------------------------------------------------------------

## 3. Monolithic Architecture

A **monolithic architecture** organizes an application as a single
deployable unit. Its user interface, business logic, and data-access
code may all live in one application codebase and are commonly released
together.

A monolith is not necessarily a single-tier system. It can contain
several logical layers while still being deployed as one unit.

### Typical structure

``` text
User / Browser
      |
      v
+---------------------------+
|     Monolithic App        |
|---------------------------|
| Presentation / API        |
| Business Logic             |
| Data Access                |
+---------------------------+
      |
      v
   Database
```
<img width="440" height="377" alt="image" src="https://github.com/user-attachments/assets/30569811-f650-48f0-b1b6-aa71cf1dd4b0" />


### Key characteristics

-   **Single deployable unit:** The application is generally built and
    released together.
-   **Often one codebase:** Application components are maintained in one
    repository, although this is not mandatory.
-   **Centralized deployment:** A release commonly updates the whole
    application.
-   **Shared resources:** Modules may share memory, processes, and
    database access.
-   **In-process communication:** Components can call one another
    without network requests.

### Advantages

-   **Simplicity:** Straightforward to build, test, run, and deploy at
    the beginning.
-   **Lower initial cost:** Usually requires less infrastructure and
    operational expertise.
-   **Efficient communication:** In-process calls avoid network overhead
    between internal components.
-   **Simpler transactions:** A single application and database can make
    transactional workflows easier.
-   **Easy local development:** Developers can often run the application
    and its dependencies with a simple setup.

### Disadvantages

-   **Scaling limitations:** The whole application may need to be scaled
    even when only one feature has high demand.
-   **Growing complexity:** A poorly structured monolith can become
    difficult to understand and change.
-   **Release coordination:** A small change may require rebuilding and
    redeploying the complete application.
-   **Shared failure domain:** A serious application-level failure can
    make the entire application unavailable.
-   **Technology constraints:** Components generally share a runtime and
    deployment model.

### Suitable for

-   Small and medium-sized applications.
-   MVPs and early-stage products.
-   Small teams.
-   Products with limited operational budgets.
-   Applications whose requirements are still changing.

## 4. Two-Tier Architecture

A **two-tier architecture** divides a system into two main tiers,
commonly a client tier and a server or data tier.

In a traditional client-server design, the client presents information
and sends requests, while the server processes requests and accesses
data. In some older or simpler systems, the client may communicate more
directly with the database.

### Typical structure

``` text
+----------------------+
| Presentation Tier    |
| Browser / Desktop    |
+----------------------+
           |
      Network/API
           |
           v
+----------------------+
| Server / Data Tier   |
| Business Logic       |
| Data Access          |
| Database             |
+----------------------+
```



### Key characteristics

-   Two main tiers with a defined communication boundary.
-   Client-server communication over a network.
-   Business logic and data responsibilities are commonly placed on the
    server.
-   The client is responsible primarily for presentation and user
    interaction.

### Advantages

-   **Separation of responsibilities:** The client and server have
    distinct roles.
-   **Centralized data protection:** Data can remain on the server
    rather than being stored in the client.
-   **Technology flexibility:** Client and server can use different
    technologies.
-   **Independent client updates:** In many web applications, the
    frontend and backend can be updated separately.
-   **Clear communication boundary:** Requests and responses pass
    through a defined interface.

### Disadvantages

-   **Network dependency:** Communication requires a working network
    connection.
-   **Server bottlenecks:** A server that handles all requests can
    become overloaded.
-   **Additional complexity:** Network communication and API contracts
    must be designed and maintained.
-   **Failure impact:** If the server or a critical database becomes
    unavailable, clients may not be able to use the application.

### Suitable for

-   Client-server applications.
-   Small and medium-sized web applications.
-   Applications with a browser or mobile client communicating with a
    backend API.
-   Systems where a clear client/server boundary is sufficient.

> **Terminology note:** Two-tier describes the number of tiers, not
> necessarily the number of code layers. A web application with a
> browser, backend API, and database is sometimes described as
> three-tier when each is treated as a separate tier.

## 5. N-Tier Architecture

**N-tier architecture**, also known as multi-tier architecture,
separates an application into multiple tiers. Each tier has a distinct
responsibility. Depending on the design, tiers may be logical layers,
separately deployed processes, or separate infrastructure.

### Common tiers

1.  **Presentation tier:** Displays information and handles user
    interaction.
2.  **Application or business logic tier:** Implements business rules
    and workflows.
3.  **Data access tier:** Handles communication with databases and
    persistence systems.
4.  **Integration tier (optional):** Connects to external APIs,
    services, or enterprise systems.

### Typical structure

``` text
+------------------------+
| Presentation Tier      |
| Web / Mobile Client    |
+------------------------+
            |
            v
+------------------------+
| Business Logic Tier    |
| Services / Use Cases   |
+------------------------+
            |
            v
+------------------------+
| Data Access Tier       |
| Repositories / ORM     |
+------------------------+
            |
            v
+------------------------+
| Database               |
+------------------------+

Optional integration tier:
Business Logic <----> External APIs / Services
```

### Advantages

-   **Separation of concerns:** Each tier has a focused responsibility.
-   **Maintainability:** Changes can often be isolated to the relevant
    tier.
-   **Security boundaries:** Access to sensitive resources can be
    restricted between tiers.
-   **Technology flexibility:** Different technologies can be used where
    appropriate.
-   **Potential independent scaling:** Separately deployed tiers can be
    scaled independently.

### Disadvantages

-   **More design effort:** Responsibilities and boundaries must be
    defined carefully.
-   **Network overhead:** Separately deployed tiers communicate over a
    network.
-   **Operational complexity:** More deployment units may require more
    configuration and monitoring.
-   **Debugging difficulty:** A request may pass through several tiers
    before an error occurs.

### Suitable for

-   Enterprise applications with complex business rules.
-   Applications that integrate with multiple data sources or external
    systems.
-   Systems requiring clear security and responsibility boundaries.
-   Applications where separate tiers genuinely need independent scaling
    or deployment.

## 6. Modular Monolithic Architecture

A **modular monolith** is a monolithic application organized into
well-defined, loosely coupled modules. The modules belong to one
application and are usually deployed together, but each module owns a
specific business responsibility.

It combines the operational simplicity of a monolith with stronger
internal boundaries.

### Typical structure

``` text
                 One Application
+------------------------------------------------+
|                                                |
|  +-------------+   +------------------------+  |
|  | User Module |   | Product Module         |  |
|  +-------------+   +------------------------+  |
|                                                |
|  +-------------+   +------------------------+  |
|  | Order Module|   | Payment Module         |  |
|  +-------------+   +------------------------+  |
|                                                |
|       Shared infrastructure / interfaces      |
+------------------------------------------------+
                       |
                       v
                    Database
```

### Key characteristics

-   One main application and usually one deployment unit.
-   Modules are organized around business capabilities.
-   Each module exposes a clear public interface.
-   Internal implementation details are hidden from other modules.
-   Modules may share infrastructure and, in many implementations, a
    database.
-   Dependencies between modules are deliberately controlled.

### Advantages

-   **Improved maintainability:** Business responsibilities are easier
    to locate and understand.
-   **Lower operational overhead:** One application is simpler to deploy
    than many independent services.
-   **Testability:** Modules can be tested with focused unit and
    integration tests.
-   **Clearer ownership:** Teams can define responsibility around
    modules.
-   **Future flexibility:** A well-isolated module may be extracted into
    a separate service if a real need arises.

### Disadvantages

-   **Boundary discipline is required:** Developers must prevent modules
    from accessing each other's internals.
-   **Shared deployment:** A module cannot usually be deployed
    independently.
-   **Shared failure domain:** A process-level failure can affect the
    whole application.
-   **Scaling limitations:** Individual modules generally cannot be
    scaled independently.

### Suitable for

-   Applications with moderate or growing complexity.
-   Products expected to evolve over time.
-   Small and medium-sized teams.
-   Teams that want clear domain boundaries without distributed-system
    overhead.
-   Systems that may later need selected services extracted.

## 7. Microservices Architecture

**Microservices architecture** structures an application as a collection
of small, independently deployable services. Each service is organized
around a business capability and communicates with other services
through well-defined interfaces, such as HTTP APIs or messaging systems.

### Typical structure

``` text
                 API Gateway
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
+-------------+ +-------------+ +-------------+
| User Service| |Order Service| |Payment      |
|             | |             | |Service      |
+-------------+ +-------------+ +-------------+
       |              |              |
       v              v              v
   User DB         Order DB       Payment DB
```

### Key characteristics

-   **Independent services:** Services can be developed and deployed
    separately.
-   **Business capability boundaries:** Each service owns a focused
    business responsibility.
-   **Decentralized data ownership:** A service is generally responsible
    for its own data.
-   **Network communication:** Services communicate through APIs or
    messages.
-   **Independent scaling:** Services can be scaled according to their
    individual workloads.
-   **Automation:** CI/CD, monitoring, and infrastructure automation are
    especially important.

### Advantages

-   **Independent scaling:** High-demand services can be scaled without
    scaling every service.
-   **Independent deployment:** Teams can release services separately.
-   **Team autonomy:** Different teams can own different services.
-   **Technology flexibility:** Services may use different technologies
    when there is a strong reason.
-   **Fault isolation potential:** A failure can be contained if
    timeouts, retries, circuit breakers, and other resilience practices
    are designed correctly.

### Disadvantages

-   **Distributed-system complexity:** Network failures, timeouts,
    retries, and partial failures must be handled.
-   **Harder debugging:** A single user request may cross several
    services.
-   **Operational overhead:** Multiple services require deployment,
    monitoring, logging, and configuration.
-   **Data consistency challenges:** Cross-service workflows may need
    eventual consistency and patterns such as sagas.
-   **Network latency:** Remote calls are generally slower and less
    predictable than in-process calls.
-   **Testing complexity:** Integration and end-to-end tests can require
    several running services.

### Suitable for

-   Large applications with independently evolving business
    capabilities.
-   Organizations with multiple teams that need independent ownership.
-   Systems with services that have substantially different scaling
    requirements.
-   Products with mature deployment, monitoring, and operational
    practices.

> Microservices are not automatically faster, cheaper, or more reliable.
> Their benefits depend on good service boundaries and the team's
> ability to operate a distributed system.

## 8. Event-Driven Architecture

**Event-driven architecture (EDA)** is an architectural style in which
components communicate by producing and consuming events. An event
records that something meaningful has happened, such as `OrderPlaced`,
`PaymentCompleted`, or `UserRegistered`.

Instead of requiring every component to call another component directly,
a producer can publish an event to a message broker. Interested
consumers subscribe and react to it.

### Typical structure

``` text
+----------------+       +------------------+
| Order Service  | ----> | Message Broker    |
| publishes      |       | / Event Bus       |
| OrderPlaced    |       +------------------+
+----------------+          |       |
                            |       |
                  +---------+       +---------+
                  v                           v
          +---------------+           +---------------+
          | Inventory     |           | Notification  |
          | Consumer      |           | Consumer      |
          +---------------+           +---------------+
```

### Key characteristics

-   Events represent facts about something that has happened.
-   Producers and consumers are loosely coupled.
-   Communication is often asynchronous.
-   A message broker or event bus may distribute events.
-   Consumers can process events independently.

### Advantages

-   **Loose coupling:** Producers do not need to know every consumer.
-   **Scalability:** Consumers can often be scaled independently.
-   **Responsiveness:** Work can be processed asynchronously.
-   **Extensibility:** New consumers can react to existing events
    without changing the producer.
-   **Resilience potential:** Queues can buffer work during temporary
    consumer outages.

### Disadvantages

-   **More complex flow:** It may be harder to understand the complete
    business process.
-   **Debugging difficulty:** Tracing an event across producers,
    brokers, and consumers requires good observability.
-   **Eventual consistency:** Consumers may update their data at
    different times.
-   **Duplicate delivery:** Consumers often need idempotent processing.
-   **Ordering and retries:** Event ordering, failed messages, and
    dead-letter handling require careful design.

### Suitable for

-   Order processing and payment workflows.
-   Notifications and background jobs.
-   Real-time data processing.
-   Systems where multiple components react to the same business event.
-   Integrations between independently operating services.

## 9. Cloud-Native Architecture

**Cloud-native architecture** is an approach to building and operating
applications so they can take advantage of cloud environments. It
commonly emphasizes automation, resilience, elasticity, observability,
and independently manageable components.

Cloud-native does not mean that an application must use microservices. A
well-designed monolith can also run in a cloud-native way.

### Common characteristics

-   **Containers:** Package applications and their dependencies
    consistently.
-   **Orchestration:** Platforms can schedule, scale, and recover
    workloads.
-   **Continuous delivery:** Automated pipelines build, test, and deploy
    changes.
-   **Declarative configuration:** Desired infrastructure and
    application state are described as configuration.
-   **Immutable infrastructure:** Changes are commonly made by replacing
    instances or images rather than manually modifying running servers.
-   **Observability:** Logs, metrics, and traces help teams understand
    system behavior.
-   **Resilience:** Health checks, redundancy, and recovery mechanisms
    help handle failures.

### Advantages

-   **Elasticity:** Resources can be adjusted to match demand.
-   **Automation:** Infrastructure and deployments can be managed
    consistently.
-   **Resilience:** Cloud platforms provide capabilities for recovery
    and redundancy.
-   **Faster delivery:** Automated pipelines support frequent releases.
-   **Resource flexibility:** Teams can choose managed services and
    infrastructure suited to their workloads.

### Disadvantages

-   **Learning curve:** Cloud platforms and their ecosystems can be
    complex.
-   **Operational complexity:** Containers, orchestration, networking,
    and observability require expertise.
-   **Cost management:** Poorly configured resources can create
    unexpected costs.
-   **Security responsibilities:** Identity, network access, secrets,
    and configuration must be managed carefully.
-   **Platform dependency:** Use of provider-specific managed services
    can make migration harder.

### Suitable for

-   Applications that need elastic infrastructure.
-   Products with frequent releases.
-   Systems that benefit from managed cloud services.
-   Organizations with the skills and budget to operate cloud
    infrastructure.

### Explore the cloud-native ecosystem

-   [Cloud Native Computing Foundation (CNCF)
    Landscape](https://landscape.cncf.io/)
-   [CNCF](https://www.cncf.io/)

## 10. Serverless Architecture

**Serverless architecture** is a cloud execution model in which the
cloud provider manages the underlying server infrastructure. Developers
deploy functions or application components and configure when they
should run.

The term *serverless* does not mean that servers do not exist. It means
that developers do not manage those servers directly.

### Typical structure

``` text
User / Event
     |
     v
API Gateway / Event Source
     |
     v
+-----------------------+
| Cloud Function        |
| Business Logic        |
+-----------------------+
     |
     +------> Managed Database
     |
     +------> Message Queue
```

### Key characteristics

-   **No direct server management:** The provider manages the underlying
    runtime infrastructure.
-   **Usage-based pricing:** Billing is often based on requests,
    execution time, and allocated resources.
-   **Automatic scaling:** The platform can scale function instances
    according to demand and provider limits.
-   **Event-driven execution:** Functions can run in response to HTTP
    requests, messages, schedules, or other events.
-   **Stateless execution model:** Functions should generally avoid
    relying on local state between invocations; persistent state belongs
    in external storage.

### Advantages

-   **Reduced infrastructure management:** Developers spend less time
    maintaining servers.
-   **Automatic scaling:** The platform handles much of the scaling
    process.
-   **Cost efficiency for some workloads:** Pay-per-use pricing can be
    economical for intermittent workloads.
-   **Fast delivery:** Small functions and managed services can be
    deployed quickly.
-   **Event integration:** Functions work naturally with queues, storage
    events, and API gateways.

### Disadvantages

-   **Vendor lock-in:** Provider-specific services and event
    integrations can make migration difficult.
-   **Cold starts:** Some platforms and configurations may introduce
    startup latency after inactivity.
-   **Execution limits:** Functions may have limits on duration, memory,
    payload size, or concurrency.
-   **Debugging complexity:** Distributed function workflows can be
    difficult to trace.
-   **Cost unpredictability:** High request volume or inefficient
    execution can increase costs.
-   **Less infrastructure control:** Developers have limited control
    over the underlying runtime environment.

### Suitable for

-   Unpredictable or intermittent workloads.
-   Background processing and scheduled tasks.
-   Event-driven integrations.
-   APIs with variable traffic.
-   Small services that fit the platform's execution limits.

## 11. How These Architectures Relate

It is useful to classify the approaches by the problem they address.

  -----------------------------------------------------------------------
  Category                Approaches              What they describe
  ----------------------- ----------------------- -----------------------
  Application structure   Monolith, modular       How code and business
                          monolith, microservices capabilities are
                                                  divided

  Deployment topology     Two-tier, N-tier        How system
                                                  responsibilities are
                                                  separated across tiers

  Communication style     Request-response,       How components interact
                          event-driven            

  Operating and hosting   Cloud-native,           How applications use
  approach                serverless              and run on
                                                  infrastructure
  -----------------------------------------------------------------------

These approaches can be combined. For example:

-   A **modular monolith** can use an **N-tier** internal design.
-   A **microservices** system can use **event-driven** communication.
-   A **monolith** can be deployed using containers on a
    **cloud-native** platform.
-   A **serverless** application can use event-driven functions.
-   A cloud-native application can be either a monolith or a collection
    of microservices.

## 12. How to Choose an Architecture

There is no universally perfect architecture. The right choice depends
on the application's requirements, the team's experience, the budget,
and the expected growth of the product.

Evaluate the following factors before making a decision.

### Technical factors

1.  **Project requirements:** What features and workflows must the
    system support?
2.  **Complexity:** How many business domains, integrations, and
    workflows are involved?
3.  **Scalability:** What traffic is expected, and are some features
    likely to need more resources than others?
4.  **Performance:** What are the response-time and throughput
    requirements?
5.  **Maintainability:** How easily should developers be able to
    understand and change the system?
6.  **Security:** What data needs protection, and where should trust
    boundaries exist?
7.  **Change frequency:** How often will features be updated, and do
    different parts need separate release schedules?

### Team and business factors

1.  **Team expertise:** Which technologies and operational practices
    does the team understand?
2.  **Team size:** How many developers and teams will work on the
    application?
3.  **Required skill set:** Does the architecture require expertise in
    distributed systems, cloud platforms, or orchestration?
4.  **Development budget:** How much can be invested in implementation?
5.  **Deployment and infrastructure budget:** What will hosting,
    monitoring, and operations cost?
6.  **Timeline:** How quickly must the first usable version be
    delivered?
7.  **Future growth:** Which requirements are likely to change as the
    product grows?

### A practical decision process

``` text
Start with requirements
          |
          v
Is the application small or early-stage?
          |
       Yes|No
          |----------------------+
          v                      v
   Start with a             Evaluate modular
   simple monolith          monolith or services
          |                      |
          v                      v
Will internal complexity   Are independent scaling,
increase significantly?    deployment, or team ownership
          |                 genuine requirements?
          v                      |
Introduce clear modules       Yes|No
and boundaries                  | 
          |                     v
          v               Consider microservices
Reassess when measurable      or event-driven
needs appear                  components
```

Do not introduce distributed architecture simply because it is popular.
Adopt additional complexity when it solves a real problem.

## 13. Comparison Table

The ratings below are general tendencies, not guarantees. Actual results
depend on implementation, workload, team skills, and infrastructure.

  ------------------------------------------------------------------------------------------------------
  Architecture    Complexity           Independent        Initial cost      Operational      Typical
                                       scaling                              effort           starting
                                                                                             speed
  --------------- -------------------- ------------------ ----------------- ---------------- -----------
  Monolithic      Low                  Low                Low               Low              Fast

  Two-tier        Low--Moderate        Depends on tier    Low--Moderate     Low--Moderate    Fast
                                       design                                                

  N-tier          Moderate             Possible when      Moderate          Moderate         Moderate
                                       tiers are                                             
                                       separately                                            
                                       deployed                                              

  Modular         Low--Moderate        Low                Low--Moderate     Low--Moderate    Fast
  monolith                                                                                   

  Microservices   High                 High               High              High             Slower

  Event-driven    Moderate--High       Depends on         Moderate          Moderate--High   Moderate
                                       consumers and                                         
                                       infrastructure                                        

  Cloud-native    Depends on design    Often high         Variable          Moderate--High   Moderate

  Serverless      Low--Moderate to     Platform-managed   Often low         Low server       Fast
                  develop;                                initially;        management, but  
                  platform-dependent                      usage-dependent   workflow         
                  to operate                                                complexity can   
                                                                            be high          
  ------------------------------------------------------------------------------------------------------

### Important comparison notes

-   **Scalability** is not the same as performance. A monolith can
    perform extremely well for many workloads.
-   **Security** is not automatically high in microservices or
    cloud-native systems. It depends on implementation and operational
    controls.
-   **Cost** depends on traffic, infrastructure, engineering time, and
    operational requirements.
-   **Maintainability** depends heavily on code quality and boundaries,
    not just the architecture label.
-   **Time to market** is often fastest with the simplest architecture
    that meets the requirements.

## 14. A Practical Recommendation

For many new web applications, start with a **modular monolith** or a
well-structured monolith.

A sensible progression is:

1.  Build a working application with clear separation of
    responsibilities.
2.  Organize code into business-focused modules.
3.  Define module interfaces and avoid unnecessary cross-module
    dependencies.
4.  Add automated tests, logging, metrics, and reliable deployment
    practices.
5.  Measure real performance and operational bottlenecks.
6.  Scale the application and database using the simplest effective
    techniques.
7.  Extract a module into a separate service only when independent
    scaling, deployment, ownership, or fault isolation provides a clear
    benefit.

For example, a Node.js backend might begin with modules such as:

``` text
src/
├── modules/
│   ├── auth/
│   ├── users/
│   ├── products/
│   ├── orders/
│   └── payments/
├── shared/
├── infrastructure/
└── app.js
```

Each module should own its business logic and expose a deliberate
interface. Avoid allowing every module to directly access every other
module's internal implementation.

**The central principle:** Start with the minimum architecture that
safely satisfies today's requirements, keep boundaries clean, and evolve
the design when evidence shows that change is necessary.

## 15. Further Reading

-   [CNCF Landscape](https://landscape.cncf.io/) --- Explore
    cloud-native projects and technologies.
-   [CNCF](https://www.cncf.io/) --- Cloud Native Computing Foundation.
-   [Martin Fowler:
    Microservices](https://martinfowler.com/articles/microservices.html)
    --- Background and trade-offs of microservices.
-   [Microsoft Architecture
    Center](https://learn.microsoft.com/en-us/azure/architecture/) ---
    Architecture guidance and reference designs.
-   [AWS Architecture Center](https://aws.amazon.com/architecture/) ---
    Cloud architecture patterns and guidance.

------------------------------------------------------------------------

*Documentation note: Architecture names are useful models, not rigid
rules. Real applications frequently combine multiple styles to meet
their specific requirements.*
