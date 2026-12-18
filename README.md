# Stress Buster – Yoga & Wellness

An early multi-page wellness web application created during my initial programming journey. The archived files date primarily to 2022. This project combines my interest in wellness with my early experience in HTML, CSS and JavaScript.

## Features

- Meditation and pranayama pages
- Walking and activity timers
- Drawing canvas and music pages
- Wellness-themed information pages
- Login-style navigation and a chat interface

## Technologies

- HTML, CSS and JavaScript
- Browser events and timers
- Multimedia and external web resources

## Run locally

Open `index.html` in a browser. For a local development server, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project context

This is a historical learning project, not a production wellness or medical service. The login and chat interfaces are early prototypes and should not be used for real personal data. Some external resources and older dependencies may no longer work. Third-party images and music remain subject to their original licenses; verify permissions before reuse.

## Firebase chat setup

The chat prototype requires your own Firebase project with Realtime Database enabled. In a local copy of `chat.html`, replace `YOUR_FIREBASE_API_KEY` and the remaining `firebaseConfig` values with your own Firebase web app configuration from Firebase Console → Project settings → Your apps. Do not commit your local credentials or configuration changes to this repository.

Firebase web API keys are visible to browsers and are not a substitute for authentication. Restrict the key to the required APIs and appropriate websites, configure Firebase Authentication and restrictive Realtime Database Security Rules, and never use a private server API key in client-side HTML. Keep the chat disabled for public use until these protections are configured. Revoke or rotate the previously exposed key in Google Cloud; deleting it from the latest file does not remove it from Git history.
