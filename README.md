# Software Design – OBE Question Paper: Solutions

website : https://swachha001.github.io/conceptcanvas/

| | |
|---|---|
| **Question Maker ID** | IT24030 (Md Kobir Hosen) |
| **Solver ID** | IT24001 (Swapnil Nag Swachha) |
| **Course** | Software Engineering and Project Management |
| **Full Marks** | 40 |

---

## Question 1: Design Fundamentals [6]

### (a) Software design vs. architectural/detailed design [2]
- **Software design:** The process of transforming requirements (SRS) into a blueprint (structure, components, interfaces, data) from which the software can be implemented.

| Architectural Design | Detailed Design |
|---|---|
| High-level; defines major components and their relationships | Low-level; defines internals of each component |
| Focus: structure, style, subsystems, connectors | Focus: classes, algorithms, data structures, interfaces |
| Done first | Done after architectural design |

### (b) Coupling and cohesion [2]
- **Coupling:** Degree of interdependence between modules.
- **Cohesion:** Degree to which elements within a single module belong together (relate to one task).
- **Good design:** Coupling → **LOW**; Cohesion → **HIGH**.

### (c) Abstraction and information hiding [2]
- **Abstraction:** Showing only essential features while suppressing irrelevant details (focus on *what*, not *how*).
- **Information hiding (encapsulation):** Hiding a module's internal design decisions/data behind a well-defined interface so internal changes do not affect other modules.

---

## Question 2: Architectural Styles (any FOUR) [8]

### 1. Layered
- **Components:** Layers (Presentation, Business, Data Access, Database).
- **Interaction:** Each layer provides services to the layer above and uses services of the layer below; only adjacent layers communicate.
- **Example:** OSI/TCP-IP network stack; enterprise web applications.

### 2. Event-based
- **Components:** Event producers (publishers), event consumers (subscribers), event bus/dispatcher.
- **Interaction:** Components announce events; registered components are notified and react implicitly (loose coupling, no direct calls).
- **Example:** GUI frameworks (button click handlers); publish/subscribe messaging systems.

### 3. Model-View-Controller (MVC)
- **Components:** Model (data + business logic), View (presentation), Controller (handles input).
- **Interaction:** Controller receives user input → updates Model → Model notifies View → View re-renders.
- **Example:** Web frameworks (Spring MVC, Django, ASP.NET MVC).

### 4. Pipes and Filters
- **Components:** Filters (process/transform data), pipes (connectors carrying data streams).
- **Interaction:** Data flows in one direction; each filter reads input from a pipe, transforms it, writes output to the next pipe. Filters are independent.
- **Example:** Unix command pipeline (`cat f | grep x | sort`); compiler stages (lexer → parser → code generator).

*(Blackboard/Repository, if chosen: central data store (blackboard) + independent knowledge sources that read/write it; e.g., speech recognition, IDEs.)*

---

## Question 3: Design Quality Metrics [10]

**Given:** Attributes: `total`, `count`, `p`, `l` → **a = 4**
Methods: `addItem`, `getTotal`, `getCount`, `pay` → **m = 4**

| Method | Attributes used |
|---|---|
| addItem | total, count |
| getTotal | total |
| getCount | count |
| pay | p, l |

### (a) CBO [1]
- Classes coupled with `Order`: `Payment`, `Logger`
- **CBO = 2**

### (b) LCOM = |P| − |Q| [2]
Method pairs (4C2 = 6):

| Pair | Shared attribute? | Set |
|---|---|---|
| addItem – getTotal | total | Q |
| addItem – getCount | count | Q |
| addItem – pay | none | P |
| getTotal – getCount | none | P |
| getTotal – pay | none | P |
| getCount – pay | none | P |

- |P| = 4, |Q| = 2
- **LCOM = 4 − 2 = 2**

### (c) LCOM2 = 1 − Σ(m·aᵢ)/(m·a) [2]
- m = 4, a = 4
- Usage count (methods using each attribute, "m·aᵢ" term = mᵢ): total = 2, count = 2, p = 1, l = 1 → Σ = 6
- m·a = 4 × 4 = 16
- LCOM2 = 1 − 6/16 = **0.625**

### (d) WMC (McCabe: conditions + 1) [2]
| Method | Conditions | Complexity |
|---|---|---|
| addItem | 0 | 1 |
| getTotal | 0 | 1 |
| getCount | 0 | 1 |
| pay | 1 (`if`) | 2 |

- **WMC = 1 + 1 + 1 + 2 = 5**

### (e) RFC [1]
- Local methods: 4 (`addItem`, `getTotal`, `getCount`, `pay`)
- Remote methods called: `p.process()`, `l.log()` = 2
- **RFC = 4 + 2 = 6**

### (f) Comment and refactoring [2]
- **Comment:** Cohesion is **low** (LCOM = 2 > 0, LCOM2 = 0.625, close to 1). The class has two unrelated responsibilities: order/cart data (`total`, `count`) and payment/logging (`p`, `l`). Method groups use disjoint attribute sets.
- **Refactoring:** *Extract Class* – move `pay()` along with `Payment` and `Logger` into a new class (e.g., `PaymentProcessor`); `Order` keeps `total`, `count`, `addItem`, `getTotal`, `getCount`.

---

## Question 4: Applying Design Patterns [8]

### (a) Pattern and justification [2]
- **Pattern: Strategy** (behavioral).
- **Justification:**
  - Each sending algorithm (Email/SMS/Push) is encapsulated in its own class behind a common interface, replacing the if-else chain.
  - New channels (e.g., WhatsApp) are added without modifying existing code (Open/Closed Principle).
  - The strategy can be swapped at runtime via a setter.

### (b) Java skeleton [4]
```java
interface NotificationStrategy {
    void send(String message);
}

class EmailStrategy implements NotificationStrategy {
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsStrategy implements NotificationStrategy {
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class NotificationService {              // Context
    private NotificationStrategy strategy;

    public void setStrategy(NotificationStrategy strategy) {
        this.strategy = strategy;
    }

    public void notifyUser(String message) {
        strategy.send(message);
    }
}
```
Usage:
```java
NotificationService service = new NotificationService();
service.setStrategy(new EmailStrategy());
service.notifyUser("Hello");
service.setStrategy(new SmsStrategy());
service.notifyUser("Hello");
```

### (c) Benefits and liability [2]
- **Benefits:**
  1. Easy extension (add WhatsApp by a new class; no change to `NotificationService`) – Open/Closed Principle.
  2. Removes conditionals; channel changeable at runtime.
- **Liability:** Increases number of classes; client must know the different strategies to choose the right one.

---

## Question 5: Enterprise Patterns and UI Design [8]

### (a) Page Controller vs. Front Controller [3]

| Aspect | Page Controller | Front Controller |
|---|---|---|
| Request handling | One controller per page/action | Single handler for all requests |
| Common logic (auth, logging) | Duplicated across controllers | Centralized in one place |
| Navigation | Simple, distributed | Centralized, flexible (dispatch to commands) |
| Best for | Small/simple sites | Large/complex sites |

- **More appropriate: Front Controller.**
- **Justification:** The system has complex navigation and role-based access (patient/doctor/admin). A single entry point centralizes authentication, authorization and routing, avoiding duplicated checks and making it easier to maintain and extend.

### (b) Inheritance mapping for Doctor hierarchy [3]

| Aspect | Single Table | Class Table | Concrete Table |
|---|---|---|---|
| Tables | One table for whole hierarchy | One table per class (parent + each subclass) | One table per concrete class |
| Joins | None | Required to load an object | None |
| Null columns | Many (unused subclass fields) | None | None |
| Superclass change | Easy | Easy | Hard (change in every table) |
| Polymorphic query | Fast, simple | Slower (joins) | Hard (union of tables) |

- **Recommendation: Single Table Inheritance.**
- **Justification:** The hierarchy is small (Doctor → GeneralPractitioner, Specialist) with few subclass-specific fields, so null columns are minimal; it gives fast queries with no joins and is simplest to maintain and query polymorphically (e.g., "all doctors" for appointments).

### (c) UI principle violated [2]
- **Violated principle:** Accessibility / not relying on color alone (also *Perceptibility/Consistency of feedback*) – red/green only is unusable for color-blind users.
- **Improvements:**
  1. Add text labels/icons (e.g., "Booked ✗" / "Free ✓") alongside colors.
  2. Use color-blind-safe palette and/or different patterns/shapes (e.g., strikethrough or greyed-out for booked slots).
