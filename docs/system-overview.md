# Automarshal system overview

This document summarizes the Automarshal platform described in the Mallenom Systems brochure and reorganizes it into a system-oriented view.

- Source: https://www.mallenom.ru/Docs/AM/Automarshal_Brochure.pdf
- Scope: product family overview, high-level architecture, capabilities, integrations, and common deployment patterns

## 1. Product family

The brochure describes Automarshal as a family of products centered on automated vehicle recognition and access control:

- **Automarshal**: the primary application platform for number plate recognition, event handling, access rules, and operator workflows
- **Automarshal.Gate**: a lighter integration-oriented edition that reads passing vehicle plates and forwards recognition events into an external system where the rest of the logic is implemented
- **Automarshal Web Client**: browser-based remote access for viewing events, cameras, and passes from phones, tablets, and desktops
- **Automarshal.SDK**: embeddable recognition toolkit for third-party software
- **Automarshal.SDK Service API**: HTTP-based recognition service with event subscription and message delivery options

## 2. What the system does

At a high level, Automarshal identifies vehicles, applies site rules, records events, and can trigger physical or logical actions such as opening a barrier or sending data to an external platform.

Typical goals include:

- automating vehicle admission to a protected territory
- replacing or simplifying manual checkpoint workflows
- maintaining vehicle whitelists, guest passes, and time-based access rules
- tracking entries, exits, parking occupancy, and transport movements
- integrating recognition results into larger ACS, parking, or logistics systems

## 3. High-level architecture

```text
IP cameras / ANPR cameras / sensors
          |
          v
  +-----------------------+
  |   Automarshal core    |
  | recognition + rules   |
  | event processing      |
  +-----------------------+
      |        |        |
      |        |        +--> Web client / operator workflows / guest passes
      |        |
      |        +-----------> External systems via HTTP, TCP/IP, SDK, RabbitMQ
      |
      +-------------------> Barriers, gates, LED panels, GSM modules,
                             card readers, traffic lights, I/O devices

                    |
                    v
              PostgreSQL storage
```

## 4. Core building blocks

### 4.1 Recognition and decision engine

The core platform performs number plate recognition and ties those results to business rules. Based on brochure examples, the decision layer can:

- allow or deny access
- match vehicles against configured access lists
- enforce date, day-of-week, time-of-day, trip-count, and parking-capacity limits
- associate recognition events with vehicle photos and journals
- notify operators or upstream systems about events

### 4.2 Operator and remote access layer

The web client extends the system to remote users and administrators. The brochure highlights support for:

- remote review of vehicle passage logs
- viewing video from connected cameras
- managing passes from desktop or mobile browsers
- delegating pass workflows to tenant or business-side operators
- residential guest vehicle workflows through connected services and mobile apps

### 4.3 Data layer

The brochure explicitly mentions **PostgreSQL** support for reliable storage and fast access to recorded data. That implies a typical deployment keeps recognition events, access records, and operator-visible history in a relational datastore.

### 4.4 Device and field integration layer

Automarshal is presented as a control point between recognition software and on-site devices, including:

- barriers and gates
- I/O modules for external device control
- induction loop controllers and vehicle detection sensors
- traffic lights
- LED information panels
- GSM modules used to trigger opening by phone call
- card readers for contactless-card entry workflows

## 5. Functional capabilities called out in the brochure

The brochure highlights a broad set of functions that can be enabled depending on the site:

### Access control and pass management

- vehicle whitelists and access lists
- guest pass creation
- time- and quota-based access restrictions
- automatic opening for approved vehicles

### Emergency and special vehicle handling

- recognition of emergency/service vehicles such as fire, ambulance, and police vehicles
- automatic barrier opening to support unobstructed access policies

### Parking and occupancy workflows

- monitoring how long a vehicle remains in frame
- interpreting first appearance as entry and disappearance as exit
- tracking multiple parking zones
- counting free parking places

### Truck, trailer, and logistics workflows

- linking a truck number and trailer number into a single record
- checking correspondence between truck and trailer on entry and exit
- reducing checkpoint congestion in logistics and warehouse sites
- helping prevent trailer theft or mismatched departure scenarios

### Speed-related events

- software-based speed measurement at the moment of recognition
- operator alerts when limits are exceeded
- forwarding those events into external systems

### Zone-based analytics

- defining multiple control zones within the frame
- generating per-zone reporting
- counting vehicles in service bays, fueling positions, or similar operational areas

## 6. Platform and deployment notes

The brochure states that Automarshal software can be installed on computers running:

- **Windows**
- **Linux**

Reference configurations in the brochure frequently mention Windows-based PCs with Core i3, i5, or i7 processors, SSD storage, and 8 to 16 GB of RAM, depending on the scenario. Those examples should be treated as bundled or reference solutions rather than universal minimum requirements.

## 7. Integration model

Integration is one of the main themes of the brochure. It describes interoperability with:

- access control systems
- video surveillance systems
- parking systems
- car wash and automotive service software
- residential access services and mobile applications
- external business logic platforms

The specific technical mechanisms mentioned include:

- **HTTP**
- **TCP/IP**
- **COM/OLE**
- **.NET SDK**
- **HTTP service API**
- **RabbitMQ** message delivery
- device connectivity over interfaces such as **Ethernet**, **RS-232**, and **RS-485**

## 8. Example deployment patterns

The brochure suggests several recurring deployment patterns.

### Enterprise gate or checkpoint

- plate recognition at entry and exit
- barrier control
- event logging and access list checks
- operator review through desktop or web client

### Residential complex

- automated vehicle admission
- guest access workflows
- integration with mobile applications and residential access services
- optional GSM-triggered opening

### Parking facility

- entry and exit accounting
- occupancy and free-space monitoring
- LED message display for drivers

### Logistics center or truck yard

- multiple recognition channels
- truck and trailer matching
- tighter checkpoint automation
- reduced queues and improved auditability

### Light-touch integration with external ACS

In the brochure, **Automarshal.Gate** is positioned for deployments where Automarshal mainly reads a vehicle plate and sends the event onward, while the external system owns the business rules and operator logic.

## 9. Implementation implications

A practical implementation based on the brochure would likely need to account for:

- camera placement and image quality for reliable recognition
- sensor selection for safe barrier automation
- event routing into site-specific ACS or operational systems
- rule design for whitelists, visitors, quotas, and exceptions
- database sizing and retention policy for event history
- role-based access for web and mobile workflows

## 10. Limitations of this summary

This document is intentionally high level. The brochure is marketing and solution-oriented, so it does not provide the full implementation detail needed for engineering design, such as:

- precise API schemas
- exact device compatibility matrices
- full performance envelopes for every configuration
- security model details
- deployment hardening guidance

Those details would need to come from vendor manuals, SDK documentation, and project-specific requirements.
