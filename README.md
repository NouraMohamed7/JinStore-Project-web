# JinStore

Front-end of a small online store, built with React and Vite. This was a practice project from a web development course, kept here as a record of the work.

The app lives in [`project/`](project/).

## Pages

| Route | What it is |
| --- | --- |
| `/` | Sign-up form |
| `/login` | Log-in form |
| `/home` | Store home |
| `/shop` | Product grid |
| `/productdetails` | Single product |
| `/productdashboard` | Product management table |

## Run it

```bash
cd project
npm install
npm run dev      # http://localhost:5173
npm run build
```

Requires Node 20 or newer.

## Stack

React 19, Vite, React Router, Bootstrap 5 (CSS and JS imported in `src/main.jsx`), react-icons, Swiper, Framer Motion.

## Status

Front end only: there is no API and no persistence, and the forms do not submit anywhere. Some screens are still rough (the sign-up fields have no labels yet).

## Author

Noura Mohamed - [GitHub](https://github.com/NouraMohamed7)
