# Real-Time Expert Session Booking System

Full-stack project using React, Node.js, Express, MongoDB and Socket.io.

## Run Backend
```bash
cd backend
npm install
npm run seed
npm run dev
```

## Run Frontend
```bash
cd frontend
npm install
npm run dev
```

Frontend: http://localhost:5173  
Backend: http://localhost:5000

## APIs
- GET /experts
- GET /experts/:id
- POST /bookings
- GET /bookings?email=
- PATCH /bookings/:id/status

## Features
- Expert listing
- Search by name
- Category filter
- Pagination
- Expert detail page
- Slots grouped by date
- Real-time slot update using Socket.io
- Booking validation
- Prevents double booking
- My bookings by email
- Booking status display
