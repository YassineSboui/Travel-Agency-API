# Travel Agency API

REST API for a travel agency app, built with Express and Mongoose on MongoDB.
It serves the [Travel-Agency-Web-App](https://github.com/YassineSboui/Travel-Agency-Web-App) Angular front end and sends e-mail through Nodemailer.

## What it does

- 32 endpoints over 7 resources: destinations, hotels, offers, reservations, users, roles and mail.
- Sign-up hashes the password with bcrypt (10 salt rounds). Login checks it and returns the user with a JWT that expires after 24 hours.
- `mongoose-unique-validator` keeps user e-mails, destination names and hotel names unique.
- Each user has a `role` field that references a role document. Listing users populates it.
- Hotel ratings must be 0 to 5 and hotel promotions 0 to 90, enforced by the schema.
- Destinations and hotels are looked up by name. Offers, reservations, users and roles are looked up by MongoDB id.
- `POST /api/mail` sends a contact-form message to the agency inbox. `POST /api/mail/sendresult` sends a message to the address in the request body; the front end uses it to tell a client whether a reservation was accepted.
- CORS headers allow any origin, so the Angular dev server can call the API from another port.

## Stack

- Node.js, Express 4, body-parser
- MongoDB with Mongoose 5 and mongoose-unique-validator
- bcrypt and jsonwebtoken
- Nodemailer (Gmail transport)

## Project structure

```
server.js            HTTP server, port from PORT or 3000
app.js               MongoDB connection, CORS headers, route mounting
routes/              one router per resource (7 files)
controllers/         request handlers
models/              Mongoose schemas
middleware/auth.js   JWT check (not mounted on any route yet)
```

## Run locally

You need Node.js and a MongoDB database (local or Atlas).

```bash
npm install
node server.js
```

The server listens on port 3000, or on `PORT` if it is set. There is no `start` script in `package.json`. `nodemon` is in the dependencies, so `npx nodemon server.js` also works and restarts on file changes.

Settings are written in the code, not read from environment variables. Replace them with your own values:

| File | Value | Placeholder |
| --- | --- | --- |
| `app.js` | MongoDB connection string | `YOUR_MONGODB_URI` |
| `controllers/mail.js` | Gmail sender, password and agency inbox | `YOUR_GMAIL_ADDRESS`, `YOUR_GMAIL_APP_PASSWORD`, `YOUR_INBOX_ADDRESS` |
| `controllers/user.js`, `middleware/auth.js` | JWT signing secret | `YOUR_JWT_SECRET` |

## API endpoints

All paths start with `/api`. No route uses the JWT middleware yet, so none of them requires a token.

| Method | Path | Auth required | Description |
| --- | --- | --- | --- |
| GET | `/api/destination` | No | List destinations |
| POST | `/api/destination` | No | Create a destination |
| GET | `/api/destination/:id` | No | Get one destination (`:id` is the name) |
| PUT | `/api/destination/:id` | No | Update a destination by name |
| DELETE | `/api/destination/:id` | No | Delete a destination by name |
| GET | `/api/hotels` | No | List hotels |
| POST | `/api/hotels` | No | Create a hotel |
| GET | `/api/hotels/:id` | No | Get one hotel (`:id` is the name) |
| PUT | `/api/hotels/:id` | No | Update a hotel by name |
| DELETE | `/api/hotels/:id` | No | Delete a hotel by name |
| GET | `/api/offre` | No | List offers |
| POST | `/api/offre` | No | Create an offer |
| GET | `/api/offre/:id` | No | Get one offer |
| PUT | `/api/offre/:id` | No | Update an offer |
| DELETE | `/api/offre/:id` | No | Delete an offer |
| GET | `/api/reservation` | No | List reservations |
| POST | `/api/reservation` | No | Create a reservation |
| GET | `/api/reservation/:id` | No | Get one reservation |
| PUT | `/api/reservation/:id` | No | Update a reservation (for example its status) |
| DELETE | `/api/reservation/:id` | No | Delete a reservation |
| POST | `/api/auth/signup` | No | Create a user with a hashed password |
| POST | `/api/auth/login` | No | Check credentials, return the user and a JWT |
| GET | `/api/auth` | No | List users with their role |
| PUT | `/api/auth/:id` | No | Update a user |
| DELETE | `/api/auth/:id` | No | Delete a user |
| GET | `/api/role` | No | List roles |
| POST | `/api/role` | No | Create a role |
| GET | `/api/role/:id` | No | Get one role |
| PUT | `/api/role/:id` | No | Update a role |
| DELETE | `/api/role/:id` | No | Delete a role (see note) |
| POST | `/api/mail` | No | Send a contact message to the agency inbox |
| POST | `/api/mail/sendresult` | No | Send a message to the address in the body |

Note: the role delete handler is meant to refuse while users still hold the role. It tests the result of `User.find`, which is always an array, so it currently refuses every request with a 400.

## Data models

- **Destination**: name (unique), abbreviation, description, image, price, longitude, latitude
- **Hotel**: name (unique), description, image, rating, nightprice, promotion, city
- **Offre**: days, rooms, adults, children, desc, destination, hotel, price, promo, images
- **Reservation**: city, checkin, days, rooms, adults, children, email, phone, destination, hotel, price, status
- **User**: email (unique), password (bcrypt hash), firstName, lastName, role
- **Role**: name
- **Mail**: name, mail, subject, text (used to build the e-mail, not saved)

## Related repo

Front end: [YassineSboui/Travel-Agency-Web-App](https://github.com/YassineSboui/Travel-Agency-Web-App), an Angular 12 app that calls this API at `http://localhost:3000`.
