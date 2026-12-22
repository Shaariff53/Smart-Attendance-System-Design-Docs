# Smart Attendance System: Software Design

A complete software engineering design for a university attendance system that confirms presence with face verification, GPS geo-fencing, time-limited QR codes and Wi-Fi/BLE proximity.

> **Scope:** this repository contains requirements, models, architecture and test planning. It does not contain a working implementation. Performance figures in the documents are design targets, not measurements.

Created by a team of four for the Software Engineering course (SEN 220) at Bahria University, Islamabad, Spring 2026.

![System architecture](images/architecture-diagram.png)

## The problem

Paper registers and single-method biometric devices are open to proxy attendance, depend on dedicated hardware and create administrative work. The design combines several independent checks on devices students already carry, and keeps an audit trail for every manual correction.

## What is included

| Document | Contents |
|---|---|
| [Milestone 1: Requirements](docs/milestone1-requirements.md) | Scope, functional and non-functional requirements, use cases |
| [Milestone 2: System modelling](docs/milestone2-modeling.md) | Context diagram, data flow, class, sequence, activity and state diagrams |
| [Milestone 3: Architecture](docs/milestone3-architecture.md) | Layered services, database schema, session state machine |
| [Milestone 4: Testing and planning](docs/milestone4-testing.md) | Test plan, sample cases, Gantt chart, risk register |
| [Full report (PDF)](report.pdf) | The submitted report |

## Design summary

**Verification flow:** scan the session QR code, verify the face, check the location, then record attendance. A failure at any step returns a specific error.

| Proposed service | Responsibility | Proposed technology |
|---|---|---|
| Auth | Login, tokens, roles | Node.js, JWT |
| Session | Class sessions and signed QR codes | Node.js |
| Verification | Face match, geo-fence, proximity | Python, FastAPI, FaceNet |
| Attendance | Records, overrides and audit log | Node.js, PostgreSQL |
| Notification | Email, SMS and push alerts | Node.js, FCM |
| Reporting | Summaries and exports | Node.js |

**Privacy decisions:** store face embeddings instead of images, expire QR codes, restrict access by role, and log every manual change with its author and reason.

## Selected diagrams

| Class diagram | Mark-attendance sequence |
|---|---|
| ![Class diagram](images/class-diagram.png) | ![Sequence diagram](images/sequence-diagram.png) |

| Attendance record states | Use cases |
|---|---|
| ![State diagram](images/state-diagram-attendance.png) | ![Use case diagram](images/use-case-diagram.png) |

The remaining diagrams are in [`images/`](images).

## Possible next step

Build a minimal prototype of the session and verification services to test the QR and geo-fence checks end to end.

## Team

See [CONTRIBUTORS.md](CONTRIBUTORS.md).
