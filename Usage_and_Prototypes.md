# AffectViz Prototype (Technical Usage Guide)

## Overview

AffectViz is an interactive prototype designed to help users explore and visualize emotional/affective patterns through a clean, modern interface.

This technical prototype is deployed and accessible online for demonstration and evaluation purposes.

---

## Live prototype

**Deployed on Vercel**

[Live demo link Here](https://affectvizdev.vercel.app)

---

## Demo Login

If you don't have an account, you can make one on the polar website to gain access to the prototype. We don't provide demo users to prefend privacy loss.

---

## How to use the prototype

### 1) Open the live site

Go to the deployed Vercel link:

- Click the **Live Demo** link above
- You'll land on the **Login screen**

### 2) Log in

Use your polar account to login

after login, you should be redirected into the main application interface.

---

### 3) Navigate the App

Once inside, you can explore:

**Dashboard / Home**

- View the main visualization and see all detailpages that link to the main data visualization.

**History page**

- See past weeks of interaction with the coral and look at the summery to get a full overview.

> This page was in development, but decided to not focus on this aspect due to time.

**Settings**

- A simple profile that shows your current data and has a log out button.

---

## Known Limitations (Prototype Notes)

This is an early-stage technical prototype. SOme expected limitations may include:

- Login malfunction where you only get redirected if you don't press the login button on the polar login page.
- Incomplete error handling.
- Some UI elements not fully polished.
- Not optimized for all screen sizes yet (build for Iphone 16 pro)

---

## Tech Stack

- **Frontend:** SvelteKit / Javascript
- **Hosting:** Vercel
- **Auth:** Polar login
- **Visualization:** D3
