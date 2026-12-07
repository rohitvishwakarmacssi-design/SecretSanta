# 🎄 Secret Santa Studio

A multi-user Secret Santa app with individual accounts, private assignments, gift wishlists, an organizer dashboard, and a date-locked printable master list. Built with Node.js, Express, PostgreSQL, and plain HTML/CSS/JavaScript.

## Features
- Email/password registration and login with salted bcrypt password hashes
- Persistent server-side sessions (7 days, HttpOnly, SameSite cookies)
- Create multiple events and share invitation codes
- Each team member joins from their own browser or device
- Organizer generates a one-time random draw (one recipient per person, no self-assignment)
- Every participant privately sees only their assigned recipient and that person's wishlist
- Members can update gift ideas and preferences after the draw
- Organizer's complete list stays **locked on the server** until the exchange date in **Asia/Kolkata**; then it can be printed or saved as PDF
- PostgreSQL persistence across redeployments

## Deploy using GitHub + Render
1. Extract this ZIP, create an empty GitHub repository, and upload **all extracted files** (including the `public` folder and `render.yaml`). Do not upload the ZIP itself as the repository content.
2. In Render, choose **New → Blueprint**, connect the GitHub repository, and select `render.yaml`.
3. Review the proposed **web service** and **PostgreSQL database** and their pricing, then deploy. The Blueprint uses paid `starter` and `basic-256mb` plans by default. You may adjust these to plans currently available in your account before deployment.
4. Render supplies the `DATABASE_URL` automatically using the database's internal connection string. Never commit a database URL or credentials to GitHub.
5. Wait for the app to deploy, then open the Render service URL.
6. Register the organizer account, create an event, share the invitation code and website URL, and ask each participant to register and join.
7. When everyone is in, the organizer clicks **Generate secret matches**. Members can immediately view their assigned recipient on their own devices.
8. On the exchange date (India time), the organizer can click **View & print full assignments** and **Print / Save as PDF**.

Render web services must listen on `0.0.0.0:$PORT`; this app does so. Render Blueprints can inject database credentials via `fromDatabase`.

## Local development
Requires Node.js 20+, PostgreSQL, and a `DATABASE_URL` environment variable.

```bash
npm install
DATABASE_URL=postgres://user:password@localhost:5432/santa npm start
```

Open `http://localhost:3000`. Database tables are created automatically on startup.

## Notes and limitations
- Anyone can register and join an event **if they know its invitation code**. Share codes privately.
- The event creator is automatically a participant. If they should not receive a gift, create the event using an account that will participate, or customize the app to support non-participating organizers.
- Joining closes after the draw; the draw cannot be regenerated or edited via the UI.
- The date lock uses **Asia/Kolkata**, not the visitor's local timezone. Adjust the event timezone in the database/code for another location.
- Wishlists are visible to the person assigned to buy for that member. Organizers can access all wishlists with the master list on exchange day.
- Email addresses are used as login IDs, but **email verification, password recovery, notifications, MFA, and invitation-code rotation are not included**. Add these before using for sensitive or large-scale events.
- Protect access to your Render account and PostgreSQL database. Database administrators have access to assignments regardless of the application date lock.
- Render plan pricing and availability can change. Review current prices before deployment.
- Run `npm run check` to verify JavaScript syntax.
