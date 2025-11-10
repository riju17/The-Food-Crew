# The Food Crew

Node.js + Express web app that showcases The Food Crew’s multi-city restaurant experience. It serves static Handlebars pages for each location, supports user flows like signup/login (backed by MySQL), and exposes reservation/contact pages with rich media from the `public` directory.

## Features
- City-specific menus and stories for Mumbai, Delhi, Kolkata, and Varanasi.
- Reservation, contact, and confirmation flows rendered via Handlebars layouts.
- Session-based auth scaffolding for future login/signup work.
- Static assets (images + JS) served directly from `/public`.
- Nodemon-based dev server with auto reload.

## Tech Stack
- Node.js 18+, Express 4, Handlebars (`hbs`), body-parser, express-session.
- MySQL for persisting users/reservations (connection configured in `index.js`).

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- Local MySQL server with a `restaurant` database (or update credentials in `index.js`)

### Installation
```bash
git clone https://github.com/riju17/The-Food-Crew.git
cd The-Food-Crew
npm install
```

1. Create a MySQL database named `restaurant`.
2. Update the credentials in `index.js` (`host`, `user`, `password`) if they differ.
3. (Optional) Seed the database with your `users` / `reservations` schema to enable login + booking.

### Running Locally
```bash
npm start
```
The app launches with Nodemon and listens on `http://localhost:20000`. Visit `/welcome` (default redirect) or `/about`, `/reservation`, `/loc`, etc.

## Project Structure
```
index.js          # Express server + routes + DB connection
public/           # Static assets (images, JS)
views/            # Handlebars templates for pages per city/flow
```

## Contributing
Issues and PRs are welcome. Please open an issue describing the change before submitting a pull request.

## License
ISC – see `package.json`.
