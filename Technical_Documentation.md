# Technical Documentation

## Overview

This document describes the integration of **GridStack** for dynamic dashboard layouts and the secure integration of the **Polar Sensor API** using **OAuth 2.0 Authorization Code Flow**.

The system supports animated layout transitions, persistent dashboards, and secure physiological data access.

---

## GridStack Integration

### Purpose

GridStack is used to provide a dynamic, drag-and-drop dashboard experience with support for resizing, layout persistence, and responsive behavior.

**Key features:**

- User-customizable dashboards
- Runtime widget management
- Persistent layouts across sessions
- Animated transitions during layout changes

<img height="200" alt="AffectViz1" src="https://github.com/user-attachments/assets/f42c29b2-525a-47d0-934c-cc57ee53dbcd" />

---

### Architecture Flow

```mermaid
flowchart LR
    UI[UI Components]
    GS[GridStack Engine]
    SM[State Manager]
    DB[(Persistence Layer)]

    UI --> GS
    GS --> SM
    SM --> DB
```

---

## Installation

```bash
npm install gridstack
```

```ts
import 'gridstack/dist/gridstack.min.css';
```

---

## Grid Installation

```ts
import { GridStack } from 'gridstack';

const grid = GridStack.init({
  column: 12,
  cellHeight: 80,
  margin: 8,
  animate: true,
  float: false
});
```

---

## Dynamic Widget Creation

```ts
grid.addWidget({
  x: 0,
  y: 0,
  w: 4,
  h: 2,
  content: `
    <div class="widget">
      <h3>Heart Rate</h3>
      <div id="hr-chart"></div>
    </div>
  `
});
```

---

## Layout Persistence

### Save Layout

```ts
const layout = grid.save();
localStorage.setItem('dashboardLayout', JSON.stringify(layout));
```

### Restore Layout

``` Restore Layout
const savedLayout = JSON.parse(
  localStorage.getItem('dashboardLayout') || '[]'
);

grid.load(savedLayout);
```

<img height="200" alt="AffectViz2" src="https://github.com/user-attachments/assets/40b63ab1-225b-4f39-b4c1-5a50580fb9ca" />

---

### GridStack Best Practices

- Debounce layout save operations
- Keep widgets lightweight
- Lazy-load heavy visuals
- Persist layouts server-side for multi-device support

---

## Polar AccessLink API Integration

### Overview

The Polar AccessLink API provides access to physiological data such as heart rate, activity, sleep, and personal profile data. All requests are authenticated using **OAuth 2.0 Authorization Code Flow.**

Data is collected via the **Polar Flow app** and accessed securely by the client application.

---

## Authentication & Authorization

### OAuth 2.0 Authorization Flow

```mermaid
sequenceDiagram
    participant User
    participant ClientApp
    participant PolarAuth
    participant PolarAPI

    User->>ClientApp: Request access
    ClientApp->>PolarAuth: Authorization request
    PolarAuth-->>User: Login and consent
    PolarAuth-->>ClientApp: Authorization code
    ClientApp->>PolarAuth: Token exchange
    PolarAuth-->>ClientApp: Access token
    ClientApp->>PolarAPI: Authenticated request
```

---

### Application Registration

Register the application in the **Polar Developer Portal** and obtain:

- CLient ID
- Client Secret
- Cleint URI

---

### Authorization Request

```http
GET https://flow.polar.com/oauth2/authorization
```

#### Query Parameters

| Parameter     | Description                 |
|--------------|-----------------------------|
| response_type| code                        |
| client_id    | Application client ID       |
| redirect_uri | Registered redirect URI     |
| scope        | accesslink.read_all         |
| state        | CSRF protection token       |

#### example request:

```text
https://flow.polar.com/oauth2/authorization?
response_type=code&
client_id=YOUR_CLIENT_ID&
redirect_uri=https://example.com/callback&
scope=accesslink.read_all&
state=randomStateValue
```

---

### Token Exchange

```http
POST https://polarremote.com/v2/oauth2/token
```

#### Headers:

```http
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)
```

#### Body:

```http
grant_type=authorization_code
code=AUTHORIZATION_CODE
redirect_uri=https://example.com/callback
```

#### Response:

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "x_user_id": "123456"
}
```

<img height="200" alt="AffectViz3" src="https://github.com/user-attachments/assets/47052d1a-0206-4504-9efc-1bd191318437" />

---


## Personal Data implementation

### Overview

Personal profile data provides user context for interpreting heart rate, activity, and sleep metrics.

#### Endpoint

```http
GET https://www.polaraccesslink.com/v3/users/{user-id}/profile
Authorization: Bearer ACCESS_TOKEN
```

#### Sample response

```json
{
  "user_id": "123456",
  "first_name": "John",
  "last_name": "Doe",
  "gender": "male",
  "birth_date": "1990-01-01",
  "height": 180,
  "weight": 75
}
```

#### Implementation notes

- Store personal data securely in the backend.
- Use this data to calculate metrics such as calories burned or VO2 max.
- Update cached data periodically to reflect changes in user profile.

---

## Sleep and Activity Data Implementation

### Overview

Polar provides detailed sleep and activity data via the AccessLink API. These can be visualized or analyzed in your dashboard for insights.

### Sleep data

#### Endpoint

```http
GET https://www.polaraccesslink.com/v3/users/{user-id}/sleep
Authorization: Bearer ACCESS_TOKEN
```

#### Sample response

```json
{
  "sleep": [
    {
      "date": "2024-01-01",
      "start_time": "2024-01-01T22:30:00Z",
      "end_time": "2024-01-02T06:30:00Z",
      "duration": 28800,
      "stages": {
        "light": 18000,
        "deep": 7200,
        "rem": 3600,
        "awake": 7200
      }
    }
  ]
}
```

#### Implementation notes

- Map sleep stages to visual widgets (charts, bars).
- Aggregate sleep quality over a week or month for trends.
- Handle missing or incomplete data gracefully.

### Activity data

#### Endpoint

```h
GET https://www.polaraccesslink.com/v3/users/{user-id}/activity
Authorization: Bearer ACCESS_TOKEN
```

#### Sample response

```json
{
  "activities": [
    {
      "date": "2024-01-01",
      "start_time": "2024-01-01T07:00:00Z",
      "duration": 3600,
      "calories": 500,
      "steps": 6000,
      "distance": 5.2
    }
  ]
}
```

#### Implementation notes

- Visualize steps, calories, and activity duration in dashboard widgets.
- Provide weekly/monthly summaries.
- Allow filtering by activity type or intensity.

<img height="200" alt="AffectViz4" src="https://github.com/user-attachments/assets/f1e492c8-b88e-4bde-85a5-4b08d4ce130c" />

---

### Nightly Recharge & Sleep Data Integration

Before any visual design work began, the system focused on **correctly integrating Polar's Nightly Recharge and sleep datasets,** as these form the foundation for recovery-based insights.

Nightly Recharge combines:

- Sleep Score
- Autonomic Nervous System recovery
- Heart rate variability

These metrics are consumed server-side and normalized for later use in visual metaphors such as coral growth.

<img height="200" alt="AffectViz5" src="https://github.com/user-attachments/assets/a182c595-ef6b-476c-81ff-8b722872fb09" />

#### Key considerations

- Nightly Recharge is **not averaged visually**
- Raw values are preserved and mapped
- Missing data never produces misleading "partial recovery" visuals

This principle later informed the **non-decaying coral growth model** used throughout the dashboard.

---

### Login Page & IOS Web App Constraints

During login page development, a platform-specific issue was encountered on **iOS Progressive Web Apps (PWAs).**

While the browser search bar background could be removed successfully, the top **system UI bar remained visible** due to WebKit limitations in standalone web apps.

Rather than forcing unreliable workarounds, this behavior was intentionally preserved to ensure stability and consistency.

<img height="200" alt="AffectViz6" src="https://github.com/user-attachments/assets/59ff3ba5-a87c-4810-b8c8-b883e05f87a0" />
<img height="200" alt="AffectViz7" src="https://github.com/user-attachments/assets/b53147d6-62c9-4c9a-aad3-08a4e0bdb5f4" />

#### CSS handling example

```css
html,
body {
  height: 100%;
  margin: 0;
  background: transparent;
}

.login-container {
  min-height: calc(
    100vh
    - env(safe-area-inset-top)
    - env(safe-area-inset-bottom)
  );
}
```

#### Design decision

- Acceot platform UI constraints
- Avoid brittle hacks
- Prioritize predictable rendering across devices

---

### Homepage Background & Water Animation

The homepage introduces an immersive underwater environment designed to support long-term engagement without overwhelming the user.

A **procedural water animation** was implemented using an HTML canvas, creating subtle motion without relying on heavy assets.

https://github.com/user-attachments/assets/b483fd79-a0a2-4050-81ef-8b2b54d8047a

#### Technical approach

- Canvas-based noise animation
- GPU-friendly rendering
- No external dependencies
- Runs independently of data updates

This animation acts as a **living backdrop,** reinforcing the organic metaphor used throughout the application.

---

### Environment Layering: Rock & Coral Base

To anchor the scene visually, a static rock layer and a coral base background were introduced.

These elements:

- Provide spatial grounding
- Separate foreground data visuals from background motion
- Improve depth perception

The coral base later became the foundation for **workout coral plumes.**

---

### Overall Score Visualization

A circular score indicator was added to prevent the user's **daily overall score.**

<img height="200" alt="AffectViz9" src="https://github.com/user-attachments/assets/84714799-3d41-46b2-af92-f6db79939472" />

#### Characteristics

- SVG-based ring
- Direct percentage mapping (0-100)
- No smoothing or interpolation
- Immediate feedback on daily performance

This component serves as a numerical anchor, balancing the more coral metaphors.



---

### Coral-Based Data Visualizations

To represent long-term behavioral patterns, AffectViz uses **coral growth metaphors.** Each coral type corresponds to a specific physiological domain.

#### Design principles

- Corals only grow, never decay
- Visual state is always derivable from raw data
- No hidden averages or smoothing
- Each coral has a fixed number of discrete states

---

#### Movement Coral (Steps)

- Base on **weekly step accumulation**
- Target: 7x10.000 steps
- 14 discrete PNG growth states
- Growth is linear and capped at 100%

```text
growth = totalWeeklySteps / 70000
state = floor(growth × 14)
```

---

#### Sleep Coral (Sleep Score)

- Based on **daily sleep score**
- Each day contributes up to **14,29%**
- Total growth capped at 100%
- Zero sleep constibutes zero growth

```text
dailyContribution = (sleepScore / 100) × 14.29
weeklyGrowth = sum(dailyContributions)
```

This prevents decay and ensures that partial recovery still matters.

---

#### Workout Coral (Daily Goal Completion)

The workout coral consists of **7 independent coral plumes**, each representing one day of the week.

- Goal: > 60 minutes of workout per day
- Workout type doesn't matter
- Binary outcome per day (visible/invisible)

This allows users to **visually read consistency,** not intensity.

<img height="200" alt="AffectViz10" src="https://github.com/user-attachments/assets/bab501e5-2b02-4767-9826-79247d53b526" />

---

### Overall Score Redesign (1 Ring → 2 Rings)

The original overall score design was based on a **single circular ring** representing a total score.

This was redesigned into **two separate rings**, each reflecting an individual metric:

| Ring | Metric | Meaning |
|------|--------|---------|
| Inner ring | Sleep score | Recovery / rest quality |
| Outer ring | Cardio load | Activity load balance |

#### Why 2 rings is better
- It makes the overall score **more explainable**
- The user can see *why* their overall score is high/low instead of guessing
- It supports a more meaningful comparison between recovery and activity

#### Color theory reasoning
Distinct colors were chosen to visually separate the rings while staying within the underwater theme:

- **Lavender (sleep)** → calm, softness, night association  
- **Peach/orange (cardio load)** → warmth, energy, activity association

These colors were selected to:
- reduce confusion between metrics
- maintain contrast against the ocean background
- create an intuitive emotional link (calm sleep vs active movement)

<img height="200" alt="AffectViz11" src="https://github.com/user-attachments/assets/9f58b762-2fb0-45d7-850b-2f79679954d7" />

---

### Coral Detail Pages (Movement / Sleep / Workout)

Each coral gained its own detail page, implemented as an overlay screen with:
- explanation text
- daily stats summary
- charts (where available)

#### Tier-based text system (Low / Medium / High)
Each coral detail page supports **3 tier states** based on the growth percentage:

| Tier | Percentage range | Purpose |
|------|------------------|---------|
| Low | lower growth | encourage improvement |
| Medium | average growth | reinforce consistency |
| High | strong growth | reward and celebrate |

This was implemented with a shared pattern:

```text
growth (0..1) → growth * 100 → scoreTier() → "low" / "medium" / "high"
```

The tier then controls which explanation text appears via the config structure:
```js
config.tiers[tier].text
```

This ensures that the app communicates feedback in a human way, rather than only through numbers.

<img height="200" alt="AffectViz12" src="https://github.com/user-attachments/assets/66e9ee63-1e75-4b21-9a09-9f10710eaa12" />
<img height="200" alt="AffectViz13" src="https://github.com/user-attachments/assets/02de4220-7717-4f23-84c7-531100e546c4" />
<img height="200" alt="AffectViz14" src="https://github.com/user-attachments/assets/b0f44813-1629-4269-a55e-4e05c2f81995" />

---

### Sea Life Reward System (Fish + Turtle)

To increase engagement and reinforce habits, the dashboard introduces sea life that appears based on user progress.

There are **4 sea life types**, each representing a healthy habit domain.

**Sea Life table**

| State (y) / Fish (X) | Step Fish | Workout Fish | Sleep fish | Turtle |
|------|---------|---------|---------|---------|
| Easy | 10k steps | 1 workout done | 7 hours or more | All fish together |
| Medium | 25k steps | 3 workouts done |  |  |
| Hard | 55k steps |  |  |  |

**Motion design reasoning (why speed differs)**

The fish are not all animated the same way on purpose:
- **Step fish** move at a moderate speed → represents steady daily movement
- **Workout fish** move slightly faster/lower → represents the active training energy
- **Sleep fish** move slower and higher → represents calm + restful behavior
- **Turtle** is slow, smooth and "special" → reward for balance and completion

This creates a visual hierarchy:
- calm habits feel calm
- intense habits feel energetic
balance rewards appear rare

https://github.com/user-attachments/assets/6f0fbb6e-86e0-43c6-ac13-3d0046be574f

---

### Sea Life Detail Page (Meaning per Fish)

A seperate detail overlay was added to explain what each sea life rewards represents.

This page supports:
- Clear descriptions for each fish
- progress counters (e.g. `2/3`)
- the turtle as a "bonus reward" condition

Example explanations included:
- Step fish → earned through step progress
- Strength fish → earned through workout sessions
- Sleep fish → earned through good sleep
- Turtle → earned when all habits are combined

This makes rewards **transparent**, preventing gamification from becoming unclear.

<img height="200" alt="AffectViz15" src="https://github.com/user-attachments/assets/756ea359-eeed-410c-a0d0-0ef02721c1ae" />

---

### Graph Integration in Coral Detail Pages

To strengthen interpretability, graphs were added to the coral overlays.

**Movement graph (steps by day)**

A D3 bar chart was implemented to show:
- steps per weekday
- today highlighted
- grid lines + axix labels

This supports:
- short-term reflection
- daily comparison
- recognition of trends over the week

**Sleep graph (donut chart)**

A D3 donut chart was implemented showing sleep stages:
- Deep
- REM
- Light
- Awake

This supports:
- sleep quality insight
- quick stage breakdown without reading raw numbers

Graph logic follows best practices:
- D3 is lazy-loaded only when opened
- chart renders once to avoid duplicate DOM nodes

<img height="200" alt="AffectViz16" src="https://github.com/user-attachments/assets/74671ba8-a68f-492f-b631-1afd916fa9c9" />
<img height="200" alt="AffectViz17" src="https://github.com/user-attachments/assets/0e50b7b9-bb9c-4ca3-957a-e62b7c272e41" />

---

### Settings Page Implementation

A settings screen was added with:
- personal information (birthday, gender, weight, height)
- logout button

The settings page supports basic user context and makes account controls accessible.

Implementation details:
- user data loaded via `/api/polar-user`
- loading + error states included

<img height="200" alt="AffectViz18" src="https://github.com/user-attachments/assets/e2329bf0-87ae-4af8-9f42-57df1f81fd76" />

---

### History Page (Weekly Coral compositions)

A history page was aaded to show up to **4 weeks** of coral growth compositions.

Key design ideas:
- each week is visualized using a "reef snapshot"
- the coral icons represent the state for that week

Implementation features:
- leads `/api/history?week=1..4`
- shows movement + sleep coral states (PNG state mapping)
- shows workout coral + plume visibility

This page supports long-term reflection and weekly comparison.

**History detail page (future attention)**

A monthly detail overlay exists but requires future improvements, such as:
- deeper explanations per week
- richer comparisons across weeks
- more meaningful "monthly recap" logic based on real trends

This work was intentionally pasued due to time constraints.

<img height="200" alt="AffectViz19" src="https://github.com/user-attachments/assets/df4c3edc-5cef-4ad7-9ed0-c9bae753775d" />
<img height="200" alt="AffectViz20" src="https://github.com/user-attachments/assets/dabf2d03-d140-4f9e-9991-739c51207864" />
<img height="200" alt="AffectViz21" src="https://github.com/user-attachments/assets/8cd2151e-8580-460a-a309-37f9b8ff2040" />

---

### Overall Score Detail Page

An overall score detail overlay was added to explain:
- what each ring represents
- why the two rings are seperate
- what the precentages mean in behavior terms

This improves transparency and keeps the score system trustworthy.

<img height="200" alt="AffectViz22" src="https://github.com/user-attachments/assets/5d849c14-5372-4550-b12f-65c76ca42d8a" />

---

### Final Refactor: Semantic Code Cleanup + Repo Finalization

After the functional app was completed, the entire codebase was refactored to improve maintainability:
- CSS was deduplicated and centralized into `app.css`
- repeated code was extracted into helper functions
- markup was rewritten with semantic HTML:
  - `<main>`, `<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`
- overlays were standardized
- comments were added for clarity
- the GitHub repository was cleaned and finalized

This final cleanup ensures:
- consistent code style
- fewer layout bugs
- easier onboarding for future developers
- easier continuation of unfinished parts (history details)

---

### Data Integration Best Practices

- Store tokens securely and encrypted
- Implement automatic token refresh
- Validate all API responses
- Handle missing or partial data gracefully
- Ensure GDPR and health-data compliance

---

### Security Guidelines

- Never expose client secrets in frontend code
- Validate OAuth **state** parameter
- Encrypt tokens at rest
- Rotate and refresh tokens before expiration

---

### Testing and Validation

- Use Polar test users during development
- Log OAuth redirect and token errors
- Simulate sensor disconnections
- Validate token expiration handling

---

### References

- GridStack Documentation
- Polar Sensor API Documentation
- OAuth 2.0 Specification (RFC 6749)

---