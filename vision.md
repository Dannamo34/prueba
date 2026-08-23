# Product Vision — Futbolix

> The vision is the team's north star. All sprints, design decisions,
> and trade-offs are evaluated against this vision.
> The Futbolix vision is aligned with the problem framing and MVP defined
> in `01-context`.

---

## Vision statement

**For** customers and football players

**who** need to find an available football field, reserve a specific date
and time, make a payment and receive confirmation without relying on
manual coordination,

**the** Futbolix

**is a** web-based football field reservation system

**that** allows customers to consult availability, create and cancel
reservations, complete a real online payment and receive reservation
confirmation through WhatsApp,

**unlike** manual reservations through phone calls, WhatsApp messages
or disconnected payment and reservation processes,

**our product** provides a centralized reservation flow that connects
field availability, reservations, real payment and WhatsApp notifications
in a single process.

---

## Team mission

Our mission is to simplify and improve the process of reserving football
fields by providing customers with a fast, transparent and reliable
digital experience.

The team seeks to help sports facility administrators manage fields,
schedules, prices, availability and reservations in a centralized system,
reducing manual coordination and reservation conflicts.

---

## Strategic pillars

The strategic pillars define the main areas that guide Futbolix product
decisions and priorities.

| Pillar | Description | Success metrics |
|--------|-------------|-----------------|
| **Simple reservation** | Customers should be able to find an available field, select a date and time, and create a reservation without unnecessary steps. | Reservation completion rate; average reservation time |
| **Reliable availability** | The system must provide accurate field and time-slot availability and prevent conflicting reservations. | Availability accuracy; double-booking rate |
| **Real payment** | Customers must be able to complete a real payment through the selected external payment provider and receive a clear payment result. | Payment completion rate; payment failure rate |
| **Clear communication** | Customers must receive timely WhatsApp notifications about successful reservations, payments and relevant reservation status changes. | Notification delivery rate; confirmation rate |
| **Efficient administration** | Administrators must have centralized control over fields, schedules, prices, availability and reservations. | Administrative task completion; reservation management accuracy |

---

## High-level roadmap

> The roadmap is aligned with the Futbolix MVP defined in `01-context`.
> The first horizon contains the functionality required to validate the
> core reservation process. Later horizons depend on feedback and
> validation obtained after the MVP.

```text
H1 — MVP
     │
     ├── Availability
     ├── Reservations
     ├── Real payment
     ├── WhatsApp notifications
     └── Administration
            │
            ▼
H2 — Iteration
     │
     ├── Improve reservation experience
     ├── Improve payment flow
     ├── Improve notifications
     └── Administrator improvements
            │
            ▼
H3 — Future growth
     │
     ├── Additional payment providers
     ├── Advanced reports
     ├── Multiple facilities
     └── Other validated product opportunities
```
| Horizon | Period | Objective | Epics / Features | Uncertainty |
|---------|--------|-----------|------------------|-------------|
| **H1 (Now)** | MVP / Initial development | Validate the complete digital football field reservation process | Availability, reservations, real payment, WhatsApp notifications, cancellation, reservation history, administrator management | Low |
| **H2 (Next)** | Post-MVP | Improve the experience based on customer and administrator feedback | Reservation improvements, payment-flow improvements, notification improvements, administrator improvements and operational reports | Medium |
| **H3 (Later)** | Future iterations | Expand the product only when validated by real usage | Multiple facilities, additional payment providers, advanced reports and other validated capabilities | High |

## Product principles

These principles guide design and prioritization decisions when there are
trade-offs.

1. **Customer first:** The reservation process must be simple and
   understandable, allowing customers to find availability, reserve and
   pay without unnecessary complexity.

2. **Trust through transparency:** Customers must always have clear
   information about field availability, reservation status and payment
   status.

3. **Payment must be real and reliable:** The MVP must use a real external
   payment provider. Payment results must be correctly associated with
   the corresponding reservation.

4. **Communication is part of the experience:** A successful reservation
   is not complete from the customer's perspective until the customer
   receives the corresponding WhatsApp confirmation.

5. **Protect the MVP scope:** New features must be evaluated against the
   defined MVP and product vision. Features that do not contribute to the
   core reservation process should be considered for later iterations.

---

## Product Definition of Done

> For the MVP, Futbolix is considered product-ready when a customer can
> successfully complete the core reservation flow and the administrator
> can manage the information required to operate the football facility.

**Objective:**

Enable customers to complete a reliable digital football field
reservation from availability consultation to real payment and WhatsApp
confirmation, while providing administrators with the necessary tools to
manage the facility.

| Key Result | Baseline | Target | Date |
|------------|----------|--------|------|
| **KR1: Successful reservation completion** | Not measured | At least 90% of initiated reservations complete successfully | End of MVP |
| **KR2: Payment completion rate** | Not measured | At least 90% of reservations that reach payment receive a confirmed payment result | End of MVP |
| **KR3: Reservation confirmation** | Manual / not measured | 100% of successfully paid reservations generate a WhatsApp confirmation | End of MVP |
| **KR4: Availability accuracy** | Not measured | At least 98% of displayed available slots are actually available | End of MVP |
| **KR5: Reservation management** | Manual / not measured | Administrators can manage fields, schedules, prices, availability and reservations through the system | End of MVP |

---

## North Star Metric

> **Percentage of reservations successfully completed with confirmed payment
> and customer notification.**

This metric represents the main value Futbolix delivers: allowing a
customer to secure a football field through a complete digital process
that includes availability, reservation, real payment and confirmation.

---

## Correlations

- **Problem framing (the why)** → `03-product/problem-framing.md`
- **Initial product context and MVP** → `01-context/`
- **Product roadmap** → `03-product/roadmap.md`
- **Product backlog** → `03-product/product-backlog.md`
- **User stories that implement the vision** → `04-requirements/user-stories.md`
- **Domain entities and business concepts** → `02-domain/`
- **Operational KPIs** → `13-operations/README.md`
