# Bhuvan Infra â€” Real Estate React Website

Responsive villa-plot and infrastructure showcase website for **Bhuvan Infra**, built with **React**, **Vite 7**, **Tailwind CSS v4**, and **Framer Motion**.


**Live Demo:** https://y-satishreddy.github.io/bhuvan-infra-react/

## Screenshots

| Desktop Hero | Desktop Overview | Mobile View |
| --- | --- | --- |
| ![Desktop Hero](screenshots/desktop-hero.png) | ![Desktop Overview](screenshots/desktop-overview.png) | ![Mobile View](screenshots/mobile-view.png) |

## Routes & Pages

- `/` â€” Home (`Home.jsx`): Hero banner, premium villa plots, expansive clubhouse, future-ready locale, and curated amenities & infrastructure
- `/about` â€” About Us (`AboutUs.jsx`)
- `/contact-us` â€” Contact Us (`ContactUs.jsx`): Enquiry form with international phone input (`intl-tel-input` / `react-phone-input-2`)

## Tech Stack

- **Core:** React `18.2.0`, React Router DOM `7.9.6`, Vite `7.2.4`
- **Styling & UI:** Tailwind CSS `4.1.17` (`@tailwindcss/vite`), React Icons `5.5.0`
- **Motion & Forms:** Framer Motion `12.23.24`, `intl-tel-input`, `react-phone-input-2`

## Project Structure

```text
src/
â”œâ”€â”€ components/   # Banner, Navbar, Footer, Projects, Clubhouse, Amenities, Contact Form
â””â”€â”€ pages/        # Home.jsx, AboutUs.jsx, ContactUs.jsx
```

## Local Setup

```bash
npm install
npm run dev
npm run build
npm run preview
```
