# Event Ticketing Platform (TicketShows)

A web app for browsing live events, picking seats on a seat map, and booking tickets, with refund requests.

## Tech Stack

- **Frontend:** Next.js, Axios, Tailwind CSS (deployed on Vercel)
- **Backend:** Node.js, Express (deployed on Render)
- **Database:** MongoDB
- **Auth:** JWT (access and refresh tokens) with cookies
- **Image uploads:** Cloudinary

## Getting Started

Install dependencies and add the environment variables in both the frontend and backend folders.

```bash
npm install
npm run dev
```

### Backend `.env`

```env
MONGODB_URL=
ACCESS_TOKEN_KEY=
ACCESS_TOKEN_EXPRIY=
REFRESH_TOKEN_KEY=
REFRESH_TOKEN_EXPRIY=
CROSS_ORIGIN=http://localhost:3000
PORT=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

### Frontend `.env`

```env
NEXT_PUBLIC_API_URL=/api/v2/users
```

Never commit `.env` files.

## API Proxy

The frontend and backend are on different domains. To avoid third-party cookie problems, `next.config.mjs` rewrites `/api/v2/*` to the Render backend.

For local backend development, change the rewrite `destination` to your local server URL. Otherwise, local requests go to the live backend.

## API Endpoints

Base path: `/api/v2/users`. 🔒 means the route uses `VerifyJWT`.

### Users

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/register` | |
| POST | `/login` | |
| GET | `/getUser` | |
| PATCH | `/refreshToken` | |
| POST | `/logout` | 🔒 |
| PATCH | `/update` | 🔒 |
| PATCH | `/updatepassword` | 🔒 |

### Events (`/event`)

| Method | Endpoint | Auth |
|---|---|---|
| GET | `/getAllEvent` | |
| GET | `/getEventById/:eventId` | |
| POST | `/createEvent` | 🔒 |
| PATCH | `/updateEvent/:eventId` | 🔒 |
| DELETE | `/deleteEvent/:eventId` | 🔒 |

### Orders (`/order`, all 🔒)

| Method | Endpoint |
|---|---|
| POST | `/createOrder` |
| GET | `/getOrder/:orderId` |
| GET | `/getMyOrder` |
| PATCH | `/payOrder/:orderId` |
| PATCH | `/cancelOrder/:orderId` |
| PATCH | `/requestRefund/:orderId` |
| GET | `/refundRequests` |
| PATCH | `/refundOrder/:orderId` |
| PATCH | `/rejectRefund/:orderId` |

### Seats (`/seats`, all 🔒)

| Method | Endpoint |
|---|---|
| POST | `/createSeat` |
| GET | `/getSeatByEvent/:eventId` |
| GET | `/getSeatById/:seatId` |
| PATCH | `/updateSeat/:seatId` |
| DELETE | `/deleteSeat/:seatId` |

### Tickets (`/tickets`, all 🔒)

| Method | Endpoint |
|---|---|
| POST | `/createTicket` |
| GET | `/getTicketByEvent/:eventId` |
| GET | `/getTicketByOrderId/:orderId` |
| GET | `/getTicketById/:ticketId` |
| PATCH | `/checkedIn` |
| DELETE | `/deleteTicket/:ticketId` |
