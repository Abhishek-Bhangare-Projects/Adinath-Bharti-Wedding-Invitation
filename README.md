# Adinath & Bharti · Wedding & Reception Invitation

An interactive, mobile-friendly 3D wedding and reception invitation built as a single-file static web page (`index.html`) using Three.js.

## Event Details

- **Couple:** Adinath Dalvi & Bharti Patare
- **Date:** Friday, 1st January 2027
- **Vidhi:** 11:11 AM
- **Reception:** 7:30 PM onwards
- **Venue:** Bhegde Lawns, Vadgaon Maval, Pune
- **Hosts:** Abhishek Bhangare & Family (The Dalvi & Patare Families)
- **Contact:** 8411020297

## Features

- Interactive 3D envelope seal & animated invitation card (Three.js)
- Responsive design tuned for mobile portrait, narrow screens, and landscape views
- Live countdown timer to the event
- Displays both Vidhi and Reception schedules
- Direct **Get directions** (Google Maps) and **Add to Google Calendar** links
- Supports switching the primary card view via URL query parameter (`?invite=vidhi` or `?invite=reception`)

## Local Preview

Open `index.html` in a browser, or run any static server from the project root:

```bash
python -m http.server 8080
```

## Deploying to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** and choose your main branch (`/ (root)`).
