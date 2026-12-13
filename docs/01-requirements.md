\# BookMyShow Lite — Requirements



\## 1. Goal

A simplified movie ticket booking system, built to learn how real booking

systems handle seat locking and concurrent bookings.



\## 2. Users (Actors)

\- \*\*Customer\*\* — browses movies and books seats

\- \*\*Admin\*\* — adds cities, theatres, screens, movies and shows



\## 3. Functional Requirements



\### Customer

1\. See the list of movies running in a selected city

2\. See shows for a movie (theatre, screen, date, time)

3\. See the seat layout of a show with each seat's status

&#x20;  (available / locked / booked)

4\. Select one or more seats — the seats are held (locked) for me

&#x20;  for a limited time (decide: 5 or 10 minutes?)

5\. Confirm the booking by completing a payment (mock payment, not real)

6\. See my booking history

7\. Cancel a booking (decide: allowed until how long before the show?)



\### Admin

1\. Add cities, theatres and screens

2\. Define the seat layout of a screen (rows, seat numbers, category)

3\. Add movies

4\. Create shows (movie + screen + date/time + price per seat category)



\## 4. Core Problems This Project Must Solve

1\. \*\*Same seat, same moment:\*\* two users select the same seat at the

&#x20;  same time — only one must get it.

2\. \*\*Abandoned seats:\*\* a user locks seats and leaves — the seats must

&#x20;  become available again automatically when the lock expires.

3\. \*\*All or nothing:\*\* a user selects 3 seats but 1 is already taken —

&#x20;  the whole request fails; no partial locking.

4\. \*\*Payment after expiry:\*\* payment succeeds but the lock already

&#x20;  expired — what happens? (decide: refund / retry if seat still free)

5\. \*\*Payment failure:\*\* the locked seats must be released.

6\. \*\*Duplicate requests:\*\* the user double-clicks "Pay" or the request is

&#x20;  retried — the booking must not be created twice.



\## 5. Non-Functional Requirements

\- \*\*No double booking, ever\*\* — correctness matters more than speed

\- Seat locks expire automatically

\- The system must behave correctly when many users book at the same time



\## 6. Out of Scope (for now)

\- Real payment gateway

\- Email / SMS notifications

\- Food \& beverages, coupons, offers

\- Reviews and ratings

\- Login with Google, etc. (simple user table is enough)



\## 7. Assumptions

\- One price per seat category per show (e.g. Silver, Gold, Recliner)

\- All times stored in one timezone

