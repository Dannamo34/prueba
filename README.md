# Problem Framing — Futbolix

> **Why this document exists:** Before designing solutions, the team must be aligned on the
> problem it solves. This document captures the problem that Futbolix is intended to solve.
> The problem definition is aligned with the MVP and scope established in `01-context`.

---

## 1. The problem in one sentence

**Customers who need to reserve a football field at a sports facility** and want to do so
without unnecessary administrative steps struggle with **knowing which fields and time
slots are available, making a reservation, completing the payment and receiving confirmation**
because **the reservation process may depend on manual communication, delayed availability
information and separate payment or notification processes**, resulting in **time lost
coordinating reservations, risk of double bookings, uncertainty about payment status and
difficulty receiving timely confirmation**.

---

## 2. Affected users

| Segment | Description | Estimated size | Priority |
|---------|-------------|----------------|----------|
| Customers / Players | People who want to consult availability, reserve a football field, make the payment and receive confirmation. | To be determined during validation | High |
| Facility Administrator | Person responsible for managing football fields, schedules, prices, availability and reservations. | 1 or more | High |

### Jobs-to-be-done (JTBD)

> What job is the user trying to do when they "hire" Futbolix?

**When** I need to play football on a specific date and time,

**I want** to check the available football fields, select a schedule, create a reservation
and complete the payment,

**so that** I can secure the field and receive confirmation without having to coordinate
the entire process manually.

### Administrator JTBD

**When** I need to manage the football facility,

**I want** to control fields, schedules, prices, availability and reservations,

**so that** I can keep the facility information updated and avoid conflicts or unavailable
time slots being offered to customers.

---

## 3. Evidence of the problem

> The initial evidence is based on the project context, requirements analysis and the
> definition of the Futbolix MVP. Additional interviews and measurements can be added
> during product validation.

| Evidence type | Source | Date | Key finding |
|--------------|--------|------|-------------|
| Requirements analysis | Initial analysis of the football field reservation process | 2026-08 | Customers need to know field availability and reserve a specific date and time. |
| Project scope analysis | Futbolix MVP definition in `01-context` | 2026-08 | The MVP requires availability consultation, reservations, cancellation, payment and reservation history. |
| Domain analysis | Futbolix domain and event analysis | 2026-08 | Reservations, payments, field availability and notifications are important business concepts that must be coordinated. |
| Process analysis | Current reservation workflow | 2026-08 | Manual coordination can create uncertainty about availability, reservation status and payment confirmation. |
| Technical validation | Product and architecture planning | 2026-08 | The product requires integration with a real external payment provider and WhatsApp notifications. |

> **Note:** No quantitative user research results are claimed at this stage. Real interview
> counts, percentages and measured time savings will be added after validation with actual
> customers and/or facility administrators.

---

## 4. Current user solution (and its problems)

> Before Futbolix, a sports facility may rely on manual or disconnected mechanisms to
> coordinate reservations, availability, payments and notifications.

| Current solution | Limitations | Cost/Friction |
|-----------------|------------|---------------|
| WhatsApp or phone communication | Availability information can become outdated and reservations depend on manual responses. | Waiting for responses and repeated communication. |
| Manual reservation records | Greater risk of duplicated reservations, human errors and difficulty tracking reservation status. | Additional administrative work. |
| Manual payment confirmation | Payment information may need to be checked separately from the reservation. | Delays in confirming reservations. |
| Separate notification process | Customers may not receive an immediate confirmation or cancellation message. | Uncertainty about reservation status. |
| Spreadsheets or basic records | Difficult to maintain real-time availability and reservation history. | Manual updates and possible data inconsistencies. |

---

## 5. Solution hypothesis

> This is the first product solution direction and is aligned with the Futbolix MVP defined
> in `01-context`.

**We believe that** a web-based football field reservation system that allows customers to
consult real-time availability, select a date and time, create and cancel reservations,
complete a real payment through an external payment provider and receive WhatsApp
notifications,

**for** customers who want to reserve football fields and administrators who manage the
sports facility,

**will achieve** a faster, more transparent and reliable reservation process, reducing
manual coordination and providing clear information about reservation and payment status.

**We will know we succeeded when** customers can complete the complete reservation flow
from availability consultation to real payment and confirmation, while administrators can
manage fields, schedules, prices, availability and reservations without relying on manual
coordination for each reservation.

---

## 6. Success metrics (North Star)

> The following metrics are initial product targets for the MVP. Actual baselines should be
> established after the first validation or pilot.

| Metric | Current baseline | 6-month target | How to measure it |
|--------|------------------|----------------|-------------------|
| Successful reservations | Not measured | At least 90% of initiated reservations complete successfully | Reservation records |
| Payment completion rate | Not measured | At least 90% of reservations that reach payment receive a confirmed payment result | Payment provider records and reservation records |
| Reservation confirmation | Manual / not measured | 100% of successfully paid reservations receive a confirmation notification | Notification logs |
| Availability accuracy | Not measured | At least 98% of displayed available slots correspond to actually available slots | Availability and reservation records |
| Cancellation processing | Manual / not measured | 100% of valid cancellations update the reservation status and release the corresponding slot | Reservation and availability records |
| Administrator management | Manual / not measured | Administrators can manage fields, schedules, prices and reservations from the system | System activity records |

**North Star Metric:**

> **Percentage of reservations successfully completed with confirmed payment and customer
> notification.**

This metric represents the main value Futbolix delivers: allowing a customer to secure a
football field successfully through the complete digital reservation flow.

---

## 7. Hypothesis risks

| Risk | Probability | Impact | Experiment to validate |
|------|-------------|--------|------------------------|
| Customers may prefer continuing to make reservations through WhatsApp or phone. | Medium | High | Test the MVP with real customers and compare adoption with the current process. |
| Customers may abandon the reservation during payment. | Medium | High | Run payment-flow tests and measure the percentage of users who complete payment. |
| The external payment provider may fail or be temporarily unavailable. | Medium | High | Test successful, rejected, cancelled and timeout payment scenarios. |
| WhatsApp notifications may fail or be delayed. | Medium | Medium | Test notification delivery and retry mechanisms with real or test numbers. |
| Availability information may become inconsistent with reservations. | Medium | High | Test concurrent reservation attempts and validate availability rules. |
| Administrators may require additional management functions. | Medium | Medium | Conduct administrator validation sessions and prioritize new requirements for later iterations. |
| The MVP scope may grow beyond the agreed functionality. | Medium | High | Review every new requirement against the defined MVP and mark non-critical features as out of scope. |

---

## 8. Out of scope (we do not solve)

> The following items are outside the Futbolix MVP. They may be considered in future
> iterations, but they are not part of the initial product scope.

- **Multiple sports facilities:** Futbolix initially manages reservations for a single sports
  facility.

- **Native mobile applications:** The MVP is a web-based system. Android and iOS native
  applications are not included in this cycle.

- **Advanced customer loyalty programs:** Points, memberships, rewards and subscription
  plans are not part of the MVP.

- **Online store or sports equipment sales:** Futbolix does not manage the sale or inventory
  of football equipment.

- **Tournament management:** Tournament creation, teams, standings and competition
  management are outside the MVP.

- **Advanced financial accounting:** Futbolix records the information necessary for the
  reservation and payment process but does not replace a complete accounting system.

- **Multiple payment providers in the MVP:** The system will integrate with the selected
  external payment provider for real payments. Additional providers can be added in future
  iterations.

- **Automated customer support chatbot:** WhatsApp is used for notifications, but a
  conversational customer-support chatbot is not part of the MVP.

- **Marketing automation:** Promotional campaigns, advertising and advanced customer
  segmentation are not included.

- **Artificial intelligence recommendations:** The MVP does not recommend schedules,
  fields or prices using AI.

---

## Correlations

- **Product vision** → `03-product/vision.md`
- **Product roadmap** → `03-product/roadmap.md`
- **Product backlog** → `03-product/product-backlog.md`
- **User stories that implement this solution** → `04-requirements/user-stories.md`
- **Domain entities identified from the problem** → `02-domain/`
- **Technical work and technical debt** → `15-project-control/technical-backlog.md`
- **Operational KPIs** → `13-operations/README.md`
- **Initial MVP and project scope** → `01-context/`

---

## Relationship with the Futbolix MVP

The problem framing is directly connected to the MVP already defined for Futbolix.

### MVP customer capabilities

The customer will be able to:

1. Consult football field availability.
2. Select a date and available time slot.
3. Create a reservation.
4. Complete a real payment through an external payment provider.
5. Receive confirmation of the reservation and payment through WhatsApp.
6. Cancel a reservation according to the defined business rules.
7. Review reservation history.

### MVP administrator capabilities

The administrator will be able to:

1. Log in to the administrative area.
2. Manage football fields.
3. Manage field availability and schedules.
4. Manage prices.
5. Manage field status.
6. Review and manage reservations.

### Core business flow

```text
Customer
   │
   │ Consult availability
   ▼
[Football Field Availability]
   │
   │ Select date and time
   ▼
[Reservation]
   │
   │ Create reservation
   ▼
[Pending Payment]
   │
   │ Real payment
   ▼
[External Payment Provider]
   │
   ├───────────────► Payment Approved
   │                       │
   │                       ▼
   │                [Reservation Confirmed]
   │                       │
   │                       ▼
   │                [WhatsApp Notification]
   │
   └───────────────► Payment Rejected
                           │
                           ▼
                    [Reservation Status]
                           │
                           ▼
                    [WhatsApp Notification]
