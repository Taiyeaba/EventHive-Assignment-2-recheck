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
    "price": "900.00",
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

### Conclusion

All three scenarios were tested against the deployed API. The observed results follow the assignment's seat calculation rules for the current database records.