
# 6. AI Review

## 6.1. Review of the AI-generated analysis

The AI-generated analysis contains errors related to requirements,
business rules, technical decisions and UML diagrams.

The following table identifies the errors, explains why they are
incorrect and proposes the necessary corrections.


| # | Location | Why it is wrong | Correction |
|---|----------|-----------------|------------|
| 1 | FR-01 | User registration and login were not explicitly requested by the client. | Keep booking and cancellation as functional requirements. Treat registration and login as open questions. |
| 2 | FR-02 | Not all bookings last one hour. Padel bookings last 90 minutes. | Padel: 90 minutes. Tennis and futsal: 60 minutes. |
| 3 | FR-03 | It is classified as a functional requirement, but speed and usability are non-functional qualities. | Move it to the non-functional requirements section. |
| 4 | FR-03 | "Fast and easy to use" is too vague and cannot be tested. | Define measurable performance and usability acceptance criteria. |
| 5 | FR-04 | The identifier FR-04 is duplicated. | Give every requirement a unique identifier, such as FR-05. |
| 6 | FR-04 | Sending a forgotten password by email is a security risk. | Use a secure password reset link instead of sending the password. |
| 7 | FR-05 | The client never requested court ratings or comments. | Remove this requirement unless the client approves it. |
| 8 | NFR-01 | Hosting is contradictory: Pedro prefers council servers, while Marta suggests the cloud. | Ask the client to decide before selecting the hosting solution. |
| 9 | NFR-02 | Java 25, Spring Boot and React were never specified by the client. | Leave the technology stack open for the technical team to decide. |
| 10 | NFR-03 | A native mobile app conflicts with Pedro's request for a responsive website. | Clarify the contradiction with the client before choosing the platform. |
| 11 | UML Use Case Diagram | Refund money is not part of Variant B. Also, login is not a requested use case and its extend relationship is unjustified. | Remove Refund money and the unsupported login relationship. |
| 12 | UML Class Diagram | A booking must be associated with exactly one court, not one or more courts. | Each Booking belongs to exactly one Court (1); each Court can have zero or many Bookings (0..*). |
