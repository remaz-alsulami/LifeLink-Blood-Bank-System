# LifeLink – Blood Bank System

System analysis and design for **LifeLink**, a blood donation system that connects donors with hospitals in real time, matching them by blood type, location, and urgency.

This is a team project for the System Analysis and Design course at the Faculty of Computing and Information Technology (FCIT), King Abdulaziz University. It is an analysis and design project: the deliverable is the requirements and UML models, not an implementation.

## The problem

Patients who need transfusions often struggle to find a suitable donor quickly. There is no unified system linking donors to those in need, and informal methods such as open calls on social media are slow and unreliable. LifeLink proposes a single platform where hospitals post donation requests and eligible donors nearby are matched and notified.

## My contribution

I was individually responsible for four sections of the report:

| Section | Deliverable | What it covers |
|---|---|---|
| 2.3 | Use Case Diagram | Actors, use cases, and the relationships between them |
| 2.4 | Use Case Descriptions | Detailed descriptions of the two core use cases |
| 2.6 | Domain Class Diagram | Conceptual classes, attributes, and associations |
| 3.4 | Design Class Diagram | Design-level classes with typed attributes and operations |

Chapter 1 (Introduction), Section 2.1 (Scenario of the System), and Section 2.2 (System Requirements) were written jointly by the whole team. The remaining sections were prepared by my teammates.

### 2.3 Use case diagram

![Use case diagram](docs/images/use-case-diagram.png)

The diagram shows who uses LifeLink and what each of them can do. The rectangle is the system boundary: use cases sit inside it and actors outside it.

**Actors.** The four human roles (Donor, Hospital Staff, Blood Bank Manager, System Administrator) are generalized from one common user actor at the top left. Registration and authentication is attached to that parent actor, so every role inherits it without the line being repeated four times. The Matching System is a non-human actor.

**Who does what**

| Actor | Use cases |
|---|---|
| Any user | User Registration & Authentication |
| Donor | Blood Donation Request, Donor Profile Management, AI-Based Matching, Donation Tracking |
| Hospital Staff | Blood Donation Request, Donation Tracking, EHR (Electronic Health Record) Integration |
| Blood Bank Manager | Donation Tracking, Blood Inventory Management |
| System Administrator | Data Security & Access Control |
| Matching System | AI-Based Matching |

**Include relationships.** A dashed `<<include>>` arrow means the base use case always runs the included one:

- User Registration & Authentication includes Two-Factor Authentication, so no login completes without the second factor.
- Blood Donation Request includes Notification Service and AI-Based Matching, so every request is matched to donors and the parties are notified.

### 2.4 Use case descriptions

| ID | Use case | Primary actor | Summary |
|---|---|---|---|
| UseCase_1 | User registration and authentication | Any user | A user registers and authenticates, with two-factor authentication as an included use case |
| UseCase_2 | Blood donation request | Donor | A donor views requests filtered by the matching engine and confirms intent to donate; the hospital is notified and the request status is updated |

Each description specifies the actors, preconditions, and postconditions.

### 2.6 Domain class diagram

![Domain class diagram](docs/images/domain-class-diagram.png)

The domain model captures the concepts of the problem and how they relate, before any design decisions. Classes have attributes only, with no types or operations.

**Inheritance.** `User` is abstract and holds what every account shares (`userId`, `name`, `email`, `phone`, `password`, `twoFactorEnabled`). `Donor`, `HospitalStaff`, `BloodBankManager`, and `SystemAdministrator` inherit from it and add their own attributes, such as `bloodType` and `lastDonationDate` for a donor.

**Associations**

| Association | Multiplicity | Meaning |
|---|---|---|
| `HospitalStaff` – `DonationRequest` | 1 to 0..* | A staff member creates any number of requests; each request has one creator |
| `Donor` – `DonationRequest` | 1 to 0..* | A donor can respond to many requests |
| `Donor` – `Donation` | 1 to 0..* | A donor's history is made up of many donations |
| `Donation` – `BloodInventory` | 1 to 1 | Each completed donation is recorded in the inventory |
| `DonationRequest` – `BloodInventory` | 1 to 1 | A request is checked against, and fulfilled from, the inventory |
| `BloodBankManager` – `BloodInventory` | 1 to 1 | The manager is responsible for the inventory |
| `AI_MatchingEngine` – `DonationRequest` | 1 to 0..* | One engine processes all requests |
| `User` – `Notification Service` | 1 to 0..* | A user receives many notifications |

### 3.4 Design class diagram

![Design class diagram](docs/images/design-class-diagram.png)

The design refines the domain model into a layered structure:

| Layer | Classes |
|---|---|
| View | `AuthView`, `DonationView` |
| Controller | `AuthController`, `DonationController` |
| Data access | `UserDA`, `RequestDA` |
| Domain and services | `User` and its subclasses, `DonationRequest`, `AI_MatchingEngine`, `Notification Service` |

Attributes are private (`-`) and typed; operations are public (`+`) with parameters and return types. Arrows show which class calls which: a view talks only to its controller, and the controller coordinates data access, the matching engine, and notifications. The views never touch the data directly.

#### How the design realizes the use cases

Every step below uses an operation that appears in the diagram.

**Use case 1: user login**

1. The user opens the login screen in `AuthView` (`navigateToLogin()`) and submits their details with `submitLoginCredentials(email, password)`.
2. `AuthController.loginUser()` looks the account up with `UserDA.findUserByEmail(email)` and checks the password with `verifyPassword(rawPassword, hashedPassword)`.
3. If the account has `twoFactorEnabled`, the view asks for the code (`show2FACode()`) and the controller checks it with `verify2FACode(userId, code)`.
4. On success, `UserDA.updateLastLogin(userId)` records the login and `redirectToDashboard(role)` sends the user to the screen for their role. On failure, `showErrorMessage()` is displayed.

**Use case 2: blood donation request**

*Part A: hospital staff create a request*

1. The staff member fills the form in `DonationView` with `fillRequestForm(bloodType, emergencyLevel, location, quantity, hospitalId)`.
2. `DonationController.processDonationRequest()` validates the input with `validateRequestData()`.
3. The request is stored through `RequestDA.createNewRequest()` with its initial status, and the view confirms with `showSuccessMessage()`.

*Part B: the system prepares requests for matching*

1. Active requests are loaded with `RequestDA.getAllActiveRequests()`.
2. `AI_MatchingEngine` narrows them with `filterByBloodType()` and `filterByLocation()`, then orders them with `prioritizeByEmergency()`.
3. `calculateMatchScore()` scores each request and `sortByMatchScore()` ranks them.

*Part C: the donor views matching requests*

1. The donor opens the requests page (`navigateToAvailableRequests()`).
2. The controller loads the donor with `UserDA.getDonorProfile(userId)` and checks eligibility with `validateDonorEligibility(donor)`, which relies on `Donor.checkEligibility(lastDonationDate, healthConditions)`.
3. If the donor is not eligible, the view shows `displayEligibilityError()`.
4. If eligible, `getAvailableRequestsForDonor(userId)` and `findMatchingRequests(donor, activeRequests)` produce the list for that donor, shown with `displayMatchingRequests(requestList)`.

*Part D: the donor confirms a donation*

1. The donor picks a request and the view calls `confirmAvailability(userId, requestId)`.
2. The controller checks eligibility again before committing, then calls `updateRequestStatus(requestId, status)`, which updates the stored request through `RequestDA.updateStatus()`.
3. `Notification Service` informs the hospital with `sendConfirmationToHospital(requestId, userId)` and sends the donor the appointment with `sendAppointmentDetails(userId, requestId)`.
4. The donor sees the result through `displayAppointmentDetails(date, time, location)`.

## Full report contents

This repository includes only my individual sections. For reference, the full team report covers:

| Chapter | Sections |
|---|---|
| 1. Introduction | Project overview, problem definition, proposed solution |
| 2. System Analysis | Scenario, requirements, use case diagram, use case descriptions, system sequence diagrams, domain class diagram |
| 3. System Design | Component diagram, detailed sequence diagrams, communication diagram, design class diagram, package diagram, deployment diagram, interface |
| 4. Conclusion | Summary and future work |

## Repository structure

```
.
├── README.md
└── docs/
    └── images/
        ├── use-case-diagram.png
        ├── domain-class-diagram.png
        └── design-class-diagram.png
```

## Team

- Lamar Saaed Almutairi
- Dan Thamer Sallam
- Remaz Bassam Alsulami

Instructor: Dr. Waad Alshehri
