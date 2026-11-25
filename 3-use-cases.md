# 3. Use Cases

## 3.1. Use case diagram

The diagram represents the complete sports centre booking system, including users, reception staff, the sports centre coordinator and club representatives.

![Use case diagram](diagrams/use-cases.png)

## 3.2. Specification: Book a court

| Field | Content |
|-------|---------|
| **ID and name** | UC-01. Book a court |
| **Actors** | User (primary actor), Reception staff (when booking on behalf of a user), Club representative (specialised user). |
| **Preconditions** | The requested booking date is within the booking period. The user is not restricted from booking. |
| **Main flow** | 1. The user or reception staff selects a sport, date and time. <br> 2. The system displays the available courts. <br> 3. The user or reception staff selects a court. <br> 4. The system checks that the court is available. <br> 5. The system checks that the user has fewer than three active bookings and is not restricted from booking. <br> 6. The system calculates the applicable price, including the lighting charge when necessary. <br> 7. The system displays the booking details and price. <br> 8. The user or reception staff confirms the booking. <br> 9. The system records the booking and displays confirmation. |
| **Alternative flows** | 2a. No courts are available: the system informs the user. <br> 4a. The selected court is already booked or closed: the system asks the user to select another court. <br> 5a. The user already has three active bookings: the system rejects the new booking. <br> 5b. The user has an active one-month booking restriction after three no-shows: the system rejects the new booking. <br> 8a. The user does not confirm: the booking is not created. |
| **Postconditions** | The booking is recorded and the selected court and time are no longer available to other users. Payment remains pending until it is made at reception before playing. |

## 3.3. Specification: Register payment at reception

| Field | Content |
|-------|---------|
| **ID and name** | UC-02. Register payment at reception |
| **Actors** | Reception staff (primary actor), User (beneficiary). |
| **Preconditions** | A booking exists and has not yet been paid. Payment must be made before playing. |
| **Main flow** | 1. The user arrives at reception before playing. <br> 2. The receptionist searches for the user's booking. <br> 3. The system displays the booking details and amount due. <br> 4. The receptionist receives the payment. <br> 5. The receptionist selects cash or card as the payment method. <br> 6. The receptionist records the payment in the system. <br> 7. The system updates the booking payment status to paid. |
| **Alternative flows** | 2a. The booking cannot be found: the receptionist checks the booking details again. <br> 3a. The booking is already paid: the system informs the receptionist and prevents duplicate payment registration. <br> 4a. The payment cannot be completed: the receptionist does not register it as paid. |
| **Postconditions** | The payment is recorded with its method and amount, and the booking is marked as paid. |

