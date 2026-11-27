# 2. Software Requirements Specification

## 2.1. Functional requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| FR-01 | Users can view the available sports courts by date, time and sport. | Must | Searching for a date and sport displays the available courts. |
| FR-02 | Users can book padel, tennis and futsal courts. | Must | A user can select an available court and create a booking. |
| FR-03 | The system must prevent double bookings for the same court and time. | Must | When a court is already booked, another user cannot book it at the same time. |
| FR-04 | Padel bookings last 90 minutes, while tennis and futsal bookings last 60 minutes. | Must | The system automatically applies the correct duration for each sport. |
| FR-05 | Users can book up to three active bookings at the same time. | Must | A user with three active bookings cannot create a fourth booking. |
| FR-06 | Users can cancel a booking up to 12 hours before its start. | Must | A cancellation 13 hours before is accepted, but a cancellation 11 hours before is rejected. |
| FR-07 | Bookings must be paid at reception before playing, in cash or by card. | Must | Reception staff can register a cash or card payment before the user starts playing.. |
| FR-08 | Reception staff can mark a booking as a no-show when a user does not arrive. After three no-shows, the user cannot book for one month. | Must | After the third recorded no-show, the system prevents new bookings for one month. |
| FR-09 | Reception staff can create bookings for users who do not use the internet. | Must | Staff can create a booking from the reception computer. |
| FR-10 | The system must allow staff to close courts for maintenance or rain. | Must | A closed court cannot be booked during the closure period. |
| FR-11 | The system must reserve fixed weekly hours for municipal sports schools. | Must | The public cannot book a court during a scheduled sports school class. |
| FR-12 | The system must open the following week's bookings every Monday at 08:00. | Must | Before Monday at 08:00 the new week is unavailable; after that time it can be booked. |
| FR-13 | Outdoor court bookings after 20:00 must include an additional one-euro lighting charge. | Must | Booking an outdoor court after 20:00 adds one euro to the price. |
| FR-14 | The system must calculate the resident price as four euros per hour. | Must | A verified resident booking a 90-minute padel session is charged 6 euros, excluding any additional lighting charge. |
| FR-15 | The system must provide statistics about court usage and monthly revenue. | Should | Staff can view reports showing court usage and monthly revenue. |
| FR-16 | Staff should be able to notify users affected by an outdoor court closure due to rain. | Should | After staff record a court closure, they can identify the affected bookings and notify the users. |
| FR-17 | The system must allow bookings only during the sports centre's opening hours: weekdays from 08:00 to 22:00 and weekends from 09:00 to 14:00. | Must | The system rejects bookings outside the opening hours. |
| FR-18 | Reception staff can verify and record whether a user is a town resident using the town register. | Must | Staff can record a user's verified resident status after checking the town register. |
| FR-19 | The system must calculate the non-resident price as eight euros per hour, based on the spreadsheet and subject to council confirmation. | Must | A non-resident padel booking lasting 90 minutes costs 12 euros, excluding any additional lighting charge. |

## 2.2. Non-functional requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| NFR-01 | The website must be responsive and usable on mobile phones and computers. | Must | The booking interface works without horizontal scrolling on mobile and desktop screens. |
| NFR-02 | The website must be accessible to users who use screen readers. | Must | A screen reader can read the booking form fields and controls correctly. |
| NFR-03 | The interface should be available in Spanish and English. | Could | Users can select Spanish or English and navigate the main booking pages in that language. |
| NFR-04 | The website should be easy to use for people with different levels of digital experience. | Should | During usability testing, users with different levels of digital experience can complete the booking process by following the clearly labelled steps without assistance. |

## 2.3. System requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| SR-01 | The application must run on the town council's Linux servers. | Must | The application can be deployed and started on a Linux server. |
| SR-02 | The system must use a PostgreSQL database. | Must | Booking and user data can be stored and retrieved from PostgreSQL. |
| SR-03 | The application must be accessible through a web browser and an internet connection. | Must | Users can access the booking website using a supported web browser. |
| SR-04 | The application data must be included in the council's existing nightly server backups. | Must | The database backup is present in the council's nightly backup records. |
