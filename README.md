# WanderLust

A full-stack Airbnb-style property listing web application built with Node.js, Express, MongoDB Atlas, EJS, and Bootstrap. Users can browse listings, sign up and log in, create and manage their own properties with Cloudinary image uploads, view interactive Mapbox locations, and post reviews.

- **Live Demo:** https://wanderlust-0sy7.onrender.com/listings
- **Repository:** https://github.com/amanraj7782/WanderLust
- **Author:** Aman Raj ([amanraj7782](https://github.com/amanraj7782))

## Features

- **User Authentication & Sessions:** Sign up, log in, and log out with Passport.js, persistent `express-session` storage via `connect-mongo`, and flash notifications.
- **Listing CRUD & Ownership:** Create, view, edit, and delete property listings with authorization checks so owners control their own posts.
- **Image Uploads:** Multipart upload handling with Multer and cloud storage via Cloudinary (`cloudConfig.js`).
- **Interactive Maps:** Listing locations rendered with Mapbox on the detail view (`views/listings/show.ejs` and `public/JS/map.js`).
- **Reviews & Ratings:** Add and remove reviews on listing detail pages.
- **Server-Side Validation & Error Handling:** Request validation with Joi schemas (`schema.js`), async error wrappers (`utils/wrapAsync.js`), and custom `ExpressError` pages (`views/listings/error.ejs`).
- **Responsive UI:** Server-rendered templates using `ejs-mate` layouts and Bootstrap.

## Tech Stack

- **Runtime & Framework:** Node.js (v22.19.0), Express.js
- **Templating & Styling:** EJS, `ejs-mate`, Bootstrap, custom CSS (`public/css/style.css`, `public/css/rating.css`)
- **Database & ODM:** MongoDB Atlas, Mongoose, `connect-mongo`
- **Auth & Middleware:** Passport.js (`passport-local`), `express-session`, `connect-flash`, `method-override`, Multer
- **External APIs & Hosting:** Cloudinary, Mapbox, Render

## Project Structure

```text
.
├── controllers/          # Route handler logic for listings, reviews, and users
├── init/                 # Database seed scripts and sample listing data
├── models/               # Mongoose schemas (Listing, Review, User)
├── public/
│   ├── css/              # Stylesheets (style.css, rating.css)
│   └── JS/               # Client scripts (map.js, script.js)
├── routes/               # Express routers (listing.js, reviews.js, user.js)
├── utils/                # ExpressError and wrapAsync helpers
├── views/
│   ├── includes/         # Navbar, footer, and flash partials
│   ├── layouts/          # Boilerplate layout
│   ├── listings/         # index, show, newpost, edit, and error templates
│   └── users/            # login and signup templates
├── .env                  # Local environment variables (gitignored)
├── .gitignore
├── cloudConfig.js        # Cloudinary & storage configuration
├── index.js              # Express app entry point
├── middleware.js         # Auth, ownership, and validation middleware
├── package.json
└── schema.js             # Joi validation schemas
```

## Environment Variables

Create a `.env` file in the project root (and configure the same keys in your Render service **Environment** settings):

```env
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_public_token
ATLASDB_URL=your_mongodb_atlas_connection_string
SECRET=your_long_random_session_secret
```

## Local Setup

1. Clone the repository and enter the project directory:
   ```bash
   git clone [https://github.com/amanraj7782/WanderLust.git](https://github.com/amanraj7782/WanderLust.git)
   cd WanderLust
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Add your `.env` file with the variables listed above.
4. Start the server:
   ```bash
   node index.js
   ```
   Or with auto-reload during development:
   ```bash
   npx nodemon index.js
   ```
5. Open `http://localhost:8080/listings` in your browser.

## Deployment Notes (Render)

- **Cold Starts:** On Render's free tier, the initial request after idle periods can take roughly 30–50 seconds while the instance wakes up.
- **Database Network Access:** Ensure MongoDB Atlas allows connections from Render (for example, `0.0.0.0/0` in Network Access) and that `ATLASDB_URL` includes your database username, password, and database name.
- **Case Sensitivity:** Linux filesystems are case-sensitive, so keep asset paths aligned with actual folder names (such as `/JS/map.js` for `public/JS/map.js`).
- **Port Binding:** `index.js` listens on `process.env.PORT || 8080`.