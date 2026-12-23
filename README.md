# Pasabay

**Shared rides. Shared costs. Better commutes.**

Pasabay is a campus ride-sharing app for the University of San Carlos. Drivers post the route they are already taking, passengers along that route request a seat, and everyone splits the fuel cost.

🏆 **2nd Place, HackUSC**

[Open the web app](https://pasabay-ten.vercel.app/)

## How it works

1. A driver sets a destination and goes online.
2. A passenger enters a pickup and drop-off point.
3. The server finds drivers whose route passes near both points, in the right direction, with a free seat.
4. The driver accepts or declines within 30 seconds.
5. Both sides follow the trip on a live map until drop-off.

## Features

**Passengers**

- Route-based matching that picks the driver who can reach the pickup point soonest
- Fare estimate with a breakdown before the ride
- Live driver location and trip status
- Ride history and ratings

**Drivers**

- Several passengers per trip, limited by the seats in the vehicle
- Separate arrived, start trip, drop-off and no-show actions for each passenger
- Fares recalculated as passengers join

**Accounts**

- Email or Google sign-in
- School ID and driver details submission
- One account that can switch between passenger and driver

## How fares are calculated

Each passenger pays a share of the trip's fuel cost based on how far they ride, plus a ₱8 matching fee.

```
fuel cost = route distance × fuel price ÷ vehicle fuel efficiency
share     = passenger distance ÷ total distance of all passengers
fare      = fuel cost × share + ₱8
```

## Tech stack

| Part | Tools |
|---|---|
| App | React Native, Expo, TypeScript, Zustand |
| Maps and routing | Leaflet, React Native Maps, OpenStreetMap, OSRM |
| Server | Node.js, Express, Socket.IO, Zod |
| Database | PostgreSQL, Drizzle ORM |
| Hosting | Vercel (web app) |

## Project structure

```
artifacts/
├── pasabay/       Expo app (web and mobile)
└── api-server/    Express API and Socket.IO server
lib/
├── db/            Database schema
├── api-zod/       Shared validation types
└── api-client-react/
```

## Run it locally

You need Node.js, [pnpm](https://pnpm.io/) and a PostgreSQL database.

1. Install the dependencies:

   ```bash
   pnpm install
   ```

2. Create `artifacts/api-server/.env`:

   ```
   PORT=3000
   DATABASE_URL=your_postgres_connection_string
   JWT_SECRET=a_long_random_string
   JWT_REFRESH_SECRET=another_long_random_string
   ```

3. Start the server. It creates the database tables on first run.

   ```bash
   pnpm --filter ./artifacts/api-server run dev
   ```

4. In a second terminal, start the app and press `w` to open it in a browser:

   ```bash
   pnpm --filter ./artifacts/pasabay run dev
   ```

The web app looks for the server at `http://localhost:3000`. To use another address, such as when testing on a phone, set `EXPO_PUBLIC_API_URL` in `artifacts/pasabay/.env`.

## Team

- Ethan Job Leones
- Jan Ethan Baltazar
- Ashton Dwayne Paro-an

## Project status

This is a hackathon prototype, built with the help of AI coding tools, and is not ready for real passengers. The main gaps are:

- **Payments:** riders can choose GCash as a payment method, but no payment is processed.
- **Verification:** school IDs and driver details can be submitted, but there is no review step yet.
- **Fuel prices:** fares use a fixed price of ₱65 per liter.
- **Demo data:** the demo mode uses preset accounts and locations.
