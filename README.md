# EventHive

## Project Overview

EventHive is a PostgreSQL database project for an event booking platform.
It stores users, events and bookings, and answers practical questions such as who booked which event, which events have never been booked, which tech events still have seats, and how much revenue each event has earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

## Design Considerations

- The database has three tables: `users`, `events` and `bookings`.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles and booking statuses use CHECK constraints instead of ENUM types, so the allowed values are easy to change later.
- A booking keeps its total price as it was on the day of booking. A later change to an event's ticket price does not change old bookings (for example, event 104 rose from BDT 300 to BDT 350 after booking 7).
- Cancelled bookings are kept with the status `cancelled` instead of being deleted, so the full booking history is preserved.
- The number of available seats of an event always stays between zero and the total number of seats.
- Event dates use `TIMESTAMPTZ`, so comparisons with a fixed Dhaka cutoff such as `2027-02-01 09:00:00+06` work in any server time zone.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically.
- SQL keywords are written in UPPERCASE and the queries use full table names instead of short aliases to keep them easy to read.

## Database Tables

### Users Table

Stores the people who use the platform.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password_hash` (required, hashed)
- `role` (`organizer` or `attendee`)
- `created_at`, `updated_at`

### Events Table

Stores the events that organizers publish.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `title` (required, not unique because two events can share a title)
- `description`
- `category` (required)
- `date` (required, `TIMESTAMPTZ`)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and `total_seats`)
- `price` (0 or more, two decimal places, in BDT)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

### Bookings Table

Stores every time a user books tickets for an event. It links users and events.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (greater than 0)
- `total_price` (0 or more, fixed at booking time)
- `status` (`confirmed` or `cancelled`)
- `created_at`, `updated_at`

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User organizes events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can book many events and an event can be booked by many users. The `bookings` table sits in the middle and holds the extra data such as tickets, status and total price. |

Foreign keys: `events.organizer_id → users.id`, `bookings.attendee_id → users.id`, `bookings.event_id → events.id`.

## ERD

[EventHive ERD](PASTE-YOUR-ERD-LINK-HERE)

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**
Show every booking with the attendee's name and the event's title, ordered by booking ID.

**Explanation:**
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both with `INNER JOIN`.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Confirmed and cancelled bookings both appear (all 15), and `ORDER BY` booking ID gives the required order.

### Query 2: NOT EXISTS

**Requirement:**
Find events that have never been booked.

**Explanation:**
For each event, the inner `SELECT` looks for any row in `bookings` that points to it.
`NOT EXISTS` keeps the event only when that search finds nothing.
An event whose bookings were all cancelled still has history, so it is not listed. Event 106 is excluded for this reason, and the result is events 103 and 105.

### Query 3: WHERE

**Requirement:**
List tech events that still have seats and start on or after 2027-02-01 09:00 (Dhaka).

**Explanation:**
Three conditions are joined with `AND`: the category is `tech`, `available_seats` is above zero, and the event date is on or after `2027-02-01 09:00:00+06` (the cutoff itself is included).
Event 103 starts exactly at the cutoff and is kept. Event 104 is filtered out because it has no seats left.
The result is sorted by start time, then by event ID.

### Query 4: GROUP BY and HAVING

**Requirement:**
Find events with more than two confirmed bookings and show the number of confirmed bookings, tickets sold and revenue.

**Explanation:**
`WHERE` removes cancelled bookings before the grouping happens, because `WHERE` filters rows.
`GROUP BY` event ID makes one group per event, which keeps events 101 and 104 separate even though they share a title.
`HAVING` then removes groups with two or fewer confirmed bookings, because `HAVING` filters groups after `COUNT` and `SUM` are calculated.
Revenue uses `SUM(total_price)`, so event 104 keeps its original prices.
The result is sorted by revenue (highest first), then by event ID, so event 101 comes before event 107 at 3000.00.

## Key Features

- Clean three-table design with proper keys and constraints
- Booking price stored at booking time
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT` and `SUM`
- Queries tested in PostgreSQL against a small sample dataset (5 users, 7 events, 15 bookings)

## Viva Video

PASTE-YOUR-VIDEO-LINK-HERE (Google Drive or YouTube, unlisted or public, and make sure it is publicly accessible)

## Conclusion

EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.