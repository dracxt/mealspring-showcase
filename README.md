<p align="center">
  <img src="images/mealspring_symbol.png" width="96" alt="MealSpring logo" />
</p>

<h1 align="center">MealSpring</h1>
<p align="center"><b>Meal planning made refreshingly simple</b></p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.mealspringapp">Google Play</a> ·
  <a href="https://app.mealspringapp.com">Web app</a> ·
  <a href="https://mealspringapp.com">Website</a>
</p>

MealSpring is a commercial product, so its source code is private. This page covers what the app does, how it is built and the main engineering decisions behind it.

---

## Screenshots

| Home | This week | Today |
|:---:|:---:|:---:|
| <img src="images/home.png" width="240" alt="Home" /> | <img src="images/meals_week.png" width="240" alt="Weekly meal plan" /> | <img src="images/meals_today.png" width="240" alt="Today's meals" /> |

| Pantry | Grocery list | Favorites |
|:---:|:---:|:---:|
| <img src="images/pantry.png" width="240" alt="Pantry" /> | <img src="images/grocery.png" width="240" alt="Grocery list" /> | <img src="images/favorites.png" width="240" alt="Favorites" /> |

| Budget | Insights | Dark mode |
|:---:|:---:|:---:|
| <img src="images/budget.png" width="240" alt="Budget" /> | <img src="images/insights.png" width="240" alt="Insights" /> | <img src="images/home_dark.png" width="240" alt="Home in dark mode" /> |

---

## Features

- **Meal planner and recipe library:** a built-in recipe catalogue, favourites, and your own recipes.
- **Pantry with expiry tracking:** shows what you have and what to use soon, with reminders.
- **Automatic grocery lists:** built from the week's meals, minus what is already in the pantry, grouped by category.
- **Budget, spending and insights:** food spending, food used versus wasted, and money saved.
- **Generated weekly meal plans:** built around goals, schedule, diet, allergies and pantry, with swaps, batch cooking and leftovers.
- **Cook mode:** step-by-step instructions with timers; pantry stock updates when a meal is marked as cooked.
- **Works worldwide:** metric, imperial and US units, about 160 currencies, light and dark mode.
- **Android and web:** Free, Plus and Premium plans.

---

## Architecture

**App (Flutter, Android and web)**
- Presentation: screens and widgets built on Material 3 and shared design tokens
- Application: Riverpod providers and controllers
- Domain: pure Dart rules for pantry matching, food cost, units and money
- Data: repositories over Drift (SQLite on Android, WebAssembly SQLite in the browser)

**Backend (Firebase)**
- Cloud Functions (TypeScript): entitlement and allowance checks, meal plan generation and validation, subscription webhooks
- Firebase Auth and App Check on every request
- Firestore holds only subscription state and short-lived request records; kitchen data is stored on the device, and a meal plan request sends only what that plan needs

**Payments**
- RevenueCat with Google Play Billing on Android, Paddle on the web, with entitlements verified on the server

| Area | Choice |
|---|---|
| UI | Flutter, Material 3, Poppins, shared theme tokens |
| State | Riverpod |
| Navigation | go_router with a custom stateful shell (each tab keeps its state; swipe between tabs) |
| Local data | Drift over SQLite: offline-first, versioned migrations, a separate database per account |
| Web | Same codebase, WebAssembly SQLite in the browser, Firebase Hosting |
| Backend | Firebase Cloud Functions (TypeScript), Firestore, Auth, App Check, FCM |
| Payments | RevenueCat, Google Play Billing, Paddle |
| Testing | About 3,400 automated tests: unit, widget, golden, database migration and backend |

---

## Engineering highlights

**Offline-first and private by design.** Kitchen data (pantry, plans, groceries, budget) lives in a local SQLite database and never syncs to a server. Each signed-in account gets its own isolated database, and switching accounts swaps databases cleanly. Users can export and restore a backup file whenever they choose.

**One codebase on Android and the web.** The database layer uses conditional imports: native SQLite on Android and a WebAssembly SQLite worker in the browser. Features that only make sense on a phone are hidden on the web rather than left half-working.

**Generated plans that are safe to use.** The language model is called only from secured Cloud Functions, and the app holds no API keys. Every generated recipe is checked on the server before the user sees it: allergens and diet, ingredient amounts, cooking-time rules, and whether the steps match the ingredients. Faulty meals are repaired or replaced. Automated comparison runs measure how many generated meals pass, and their results guided each improvement to the checks.

**Security and billing.** App Check is enforced on every callable Function (Play Integrity on Android, reCAPTCHA Enterprise on the web). Subscription status and weekly allowances are decided on the server, and requests carry idempotency keys, so a retry is never charged twice.

**One rule per concept.** Shared, framework-free modules answer "do I have this ingredient?", "what did this meal cost?" and "how should this amount be shown?" for every feature, so the pantry, grocery list, cooking and budget always agree.

**Units and money done properly.** Metric, imperial and US customary units, careful conversion between weight, volume and counted items, and each currency formatted with its own number of decimal places.

**Tested and accessible.** Thousands of automated tests, including a migration test for every database upgrade path. Screens are checked at 320 px wide, at 1.5x text size, and in light and dark mode.

---

## By the numbers

- 465 Dart source files
- 72 database schema versions, each with tested migrations
- About 3,400 automated Flutter tests, plus backend tests for the Cloud Functions
- Shipped on Google Play and the web

---

## About

Designed and built by **Matt**: product design, app, backend, billing and website.

[Profile](https://github.com/dracxt)
