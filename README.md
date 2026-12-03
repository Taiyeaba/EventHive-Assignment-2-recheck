# Problem-1

## Update Event API — Verification Report

### API Information

**Method:** PATCH  
**Base URL:** `https://deploy-olive-phi-50.vercel.app/api/v1/events/1`

### Login API — Authentication Details

**Endpoint:** `https://deploy-olive-phi-50.vercel.app/api/v1/auth/login`

**Request Body:**
```json
{

  "email": "sarah@eventhive.com",
  "password": "securePassword123"

}
```

**Successful Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": 1,
      "name": "Sarah Connor",
      "email": "sarah@eventhive.com",
      "role": "organizer"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6Im9yZ2FuaXplciIsImlhdCI6MTc5NjI3MTQxNywiZXhwIjoxNzk2ODc2MjE3fQ.NQmq2Nr2_nI0SM9MmB68SBNAu-sONSf9yuBal8fLYzc"
  }
}

```

### Test 1: Update Total Seats Below Confirmed Bookings

**Request Body:**
```json
{
  "total_seats": 2
}
```

**Response:**
```json
{
  "success": false,
  "message": "Total seats cannot be less than confirmed bookings"
}
```

### Test 2: Increase Total Seats

**Request Body:**
```json
{
  "total_seats": 60
}
```
**Response:**
```json
{
  "success": true,
  "message": "Event updated successfully",
  "data": {
    "id": 1,
    "title": "Updated React Developer Meetup",
    "description": "A meetup for React developers",
    "category": "Technology",
    "date": "2026-12-15T10:00:00.000Z",
    "location": "Dhaka",
    "total_seats": 60,
    "available_seats": 52,
    "price": "800.00",
    "organizer_id": 1,
    "created_at": "2026-11-28T15:36:44.490Z",
    "updated_at": "2026-12-03T04:31:18.647Z"
  }
}
```

**Observed Result:**
- Total Seats: 60
- Confirmed Bookings: 8
- Available Seats: 52

**Calculation:**
```text
Available Seats = Total Seats - Confirmed Tickets
                = 60 - 8
                = 52
```

### Test 3: Update Only Event Price

**Request Body:**
```json
{
  "price": 1000
}
```
**Response:**
```json
{
  "success": true,
  "message": "Event updated successfully",
  "data": {
    "id": 1,
    "title": "Updated React Developer Meetup",
    "description": "A meetup for React developers",
    "category": "Technology",
    "date": "2026-12-15T10:00:00.000Z",
    "location": "Dhaka",
    "total_seats": 60,
    "available_seats": 52,
     "price": "1000.00",
    "organizer_id": 1,
    "created_at": "2026-11-28T15:36:44.490Z",
    "updated_at": "2026-12-03T04:32:31.479Z"
  }
}
```

**Observed Result:**
- Price: 1000
- Available Seats: 52

The available seats remained unchanged after updating only the price.

# Problem-2

# Delete Event API — Complete Testing Report

```json
{

  "email": "tanjim@eventhive.com",
  "password": "securePasswddsord123"
}

```
**Important:** উপরের Email দিয়ে Login করে যে JWT Token পাওয়া যাবে, সেটিই নিচের সব Delete API Test-এ Bearer Token হিসেবে ব্যবহার করতে হবে।

---

## Test 1 — Prevent Deleting an Event with Confirmed Bookings

**Purpose:** Verify that an event cannot be deleted if it has confirmed bookings.

**Method:** `DELETE`

**Request URL:**

`https://deploy-olive-phi-50.vercel.app/api/v1/events/9`

**Authorization:** Bearer Token (Login response থেকে পাওয়া Token)

**Actual Response:**

```json
{
  "success": false,
  "message": "Cannot delete event with confirmed bookings"
}
```

**Result: PASSED**

Confirmed bookings থাকা Event Delete করা যায়নি। API সঠিকভাবে deletion reject করেছে।

---

## Test 2 — Owner Deletes Their Own Event

**Purpose:** Verify that an organizer can delete their own event when it has no confirmed bookings.

**Method:** `DELETE`

**Request URL:**

` https://deploy-olive-phi-50.vercel.app/api/v1/events/15`

**Authorization:** Bearer Token (একই Login Token)

**Actual Response:**

```json
{
  "success": true,
  "message": "Event deleted successfully",
  "data": null
}

```

**Result: PASSED**

Organizer নিজের তৈরি confirmed booking-বিহীন Event সফলভাবে Delete করতে পেরেছে।

---

##  Examiner's Suggested Test — Delete Event ID 14

**Method:** `DELETE`

**Request URL:**

`https://deploy-olive-phi-50.vercel.app/api/v1/events/14`

**Authorization:** Bearer Token (একই Login Token)

**Body:** Empty

**Expected Status:** `200 OK`

**Expected Response:**

```json
{
  "success": true,
  "message": "Event deleted successfully",
  "data": null
}
```
# problem -3 

## Booking Module — Examiner Issues, Fixes & Final Verification



#### Test 1 — Attendee Books 2 Tickets

{
  "name": "toiba",
  "email": "toiba@eventhive.com",
  "password": "scuredsfdPasswddsord123",
   "role": "attendee"
}

I used this account’s Bearer Token for authentication.


**Method:** POST

**Endpoint:** `https://deploy-olive-phi-50.vercel.app/api/v1/bookings`

**Request Body:**

```json
{
  "event_id": 1,
  "tickets_booked": 2
}
```

**Result:** Booking created successfully.

```json
{
  "success": true,
  "message": "Tickets booked successfully",
  "data": {
    "id": 14,
    "event_id": 1,
    "attendee_id": 5,
    "tickets_booked": 2,
    "total_price": "2000.00",
    "status": "confirmed",
    "created_at": "2026-12-03T06:41:03.455Z",
    "updated_at": "2026-12-03T06:41:03.455Z"
  }
}
```

#### Test 2 — Available Seats Decrease

After booking 2 tickets for Event ID 1, the Neon PostgreSQL database showed:

| Field | Value |
|---|---:|
| total_seats | 60 |
| available_seats | 50 |

The available seats decreased by 2 after booking.

#### Test 3 — My Bookings List

**Method:** GET

**Endpoint:** `https://deploy-olive-phi-50.vercel.app/api/v1/bookings`

The API successfully returned the authenticated user's bookings.

#### Test 4 — Attendee Cancels Their Booking

**Method:** PATCH

**Endpoint:** `https://deploy-olive-phi-50.vercel.app/api/v1/bookings/14/cancel`

```json
{
  "success": true,
  "message": "Booking cancelled successfully",
  "data": {
    "id": 14,
    "event_id": 1,
    "attendee_id": 5,
    "tickets_booked": 2,
    "total_price": "2000.00",
    "status": "cancelled",
    "created_at": "2026-12-03T06:41:03.455Z",
    "updated_at": "2026-12-03T06:46:06.820Z"
  }
}
```

#### Test 5 — Available Seats Restored After Cancellation

Database verification for Event ID 1:

| Stage | available_seats |
|---|---:|
| Before cancellation | 50 |
| After cancellation | 52 |

The 2 cancelled seats were successfully restored.

#### Test 6 — Organizer Books Another Organizer's Event

{
  "name": "tanjim",
  "email": "tanjim@eventhive.com",
  "password": "securePasswddsord123",
  "role": "organizer"
}

now , I used this account’s Bearer Token for authentication.

**Method:** POST

**Endpoint:** `https://deploy-olive-phi-50.vercel.app/api/v1/bookings`

**Request Body:**

```json
{
  "event_id": 1,
  "tickets_booked": 2
}
```

```json
{
  "success": true,
  "message": "Tickets booked successfully",
  "data": {
    "id": 15,
    "event_id": 1,
    "attendee_id": 4,
    "tickets_booked": 2,
    "total_price": "2000.00",
    "status": "confirmed",
    "created_at": "2026-12-03T06:52:00.715Z",
    "updated_at": "2026-12-03T06:52:00.715Z"
  }
}
```

This confirms that an organizer can book another organizer's event.

#### Test 7 — Organizer Cancels Their Own Booking

**Method:** PATCH

**Endpoint:** `/deploy-olive-phi-50.vercel.app/api/v1/bookings/15/cancel`
```json
{
  "success": true,
  "message": "Booking cancelled successfully",
  "data": {
    "id": 15,
    "event_id": 1,
    "attendee_id": 4,
    "tickets_booked": 2,
    "total_price": "2000.00",
    "status": "cancelled",
    "created_at": "2026-12-03T06:52:00.715Z",
    "updated_at": "2026-12-03T06:53:35.657Z"
  }
}
```

#### Test 8 — Organizer Cancellation Restores Available Seats

After Organizer ID 4 cancelled Booking ID 15, the database showed:

| Field | Value |
|---|---:|
| total_seats | 60 |
| available_seats | 52 |

The 2 seats were successfully restored.

---
Test 9: Organizer Cannot Book Their Own Event

Purpose: Verify that an organizer cannot book their own event.

Login Account:

Email: sarah@eventhive.com
Pass : securePassword123
Role: Organizer

Authentication:
Logged in using the organizer account and used the generated JWT token in the Authorization header.

**Request:**
- Method: `POST`
- Endpoint: `https://deploy-olive-phi-50.vercel.app/api/v1/bookings`


**Request Body:**
```json
{
  "event_id": 1,
  "tickets_booked": 2
}
```

**Response:**
```json
{
  "success": false,
  "message": "You cannot book your own event"
}
```

**Observed Result:**

The API successfully rejected the booking request because the logged-in organizer owns the requested event. No booking was created.

**Status:** Passed




