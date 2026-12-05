# Moonlit - dating app front end

A responsive front end for a dating app that connects strangers. It works on a laptop and on a phone.
Built with HTML, CSS, JavaScript and React (no install or build step needed).

## What's inside

```
moonlit-app/
  index.html      page shell, loads React
  styles.css      all the design (mobile first, laptop layout from 860px)
  app.js          the React app (sign up, discover, matches, chat, profile)
  manifest.json   lets phones "Add to Home Screen" like a real app
  images/         your logo in the sizes the app needs
```

## Run it on your laptop

Open a terminal in this folder and start a small local server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.
(Or in VS Code, install the "Live Server" extension and click "Go Live".)

You need a server because `app.js` is loaded as a separate file, and browsers block that when you
double-click `index.html`.

## Try it on your phone

1. Connect your phone and laptop to the same Wi-Fi.
2. Find your laptop's IP address (Windows: `ipconfig`, Mac/Linux: `ifconfig`), for example `192.168.1.20`.
3. Keep the server running, then open `http://192.168.1.20:8000` in your phone's browser.
4. Optional: use the browser menu and choose "Add to Home Screen" to get an app icon.

## What works now

- Sign up with an 18+ age check, city and interests
- Swipe cards: drag on a phone, drag or use the left and right arrow keys on a laptop
- "It's a match" popup, a matches page and a chat with simulated replies
- Edit your profile
- Everything is saved in the browser (localStorage), so a refresh keeps your data

## What is not built yet (next steps)

This is the front end only, so the people and chat replies are demo data.
For a real app you will need a back end:

1. Django + Django REST Framework API, with MySQL for users, likes, matches and messages
2. Login with secure passwords (JWT or sessions)
3. Real photo upload and storage
4. Real-time chat (Django Channels / WebSockets)
5. Safety features: report and block users, photo and age verification

You already know Django and MySQL, so that is a good next stage.
