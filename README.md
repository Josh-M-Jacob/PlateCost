# PlateCost
PlateCost 🍽️

PlateCost is a lightweight, mobile-first Progressive Web App (PWA) designed to effortlessly track daily meals, fixed meal rates, and miscellaneous food expenses. Built with zero external dependencies using vanilla HTML, CSS, and JavaScript, it keeps your daily dining budget organized right in your browser's local storage.

✨ Features

Interactive Calendar View: Navigate months seamlessly, spot logged days at a glance with visual indicators, and tap any date to toggle Breakfast, Lunch, or Dinner.

Customizable Meal Rates: Configure default fixed costs for Breakfast, Lunch, and Dinner so meal subtotals calculate automatically whenever checked.

Miscellaneous Expense Logging: Add extra daily items (like snacks, coffee, or beverages) with descriptions and amounts, complete with a live running cost breakdown.

Monthly Expense Summary: View a clean, chronological list of recorded days for any month alongside a grand total and logged-day counter.

Inline Record Editing: Tap any logged day in the Expense Summary to modify meals, add/remove miscellaneous items, or delete the record entirely.

Offline-Ready & Installable (PWA): Includes a built-in web manifest and persists all records locally via localStorage—no backend or internet connection required.

🚀 Getting Started

Since PlateCost is a self-contained single-file web application, getting started takes less than a minute.

Prerequisites

Any modern web browser (Chrome, Safari, Firefox, Edge).

(Optional) A local static server (such as VS Code Live Server or Python) if you want to test PWA installation prompts locally.

Installation

Clone the repository:

git clone https://github.com/yourusername/platecost.git


Navigate to the project directory:

cd platecost


Launch the application:
Open index.html directly in your browser, or serve it locally:

# Using Python 3
python -m http.server 8000


Then visit http://localhost:8000 in your browser.

💻 Usage

Log Meals: Tap Calendar on the home screen, select a date, and check off Breakfast, Lunch, or Dinner. Click Rates anytime to adjust your fixed meal prices.

Add Extra Expenses: Tap Expenses → to enter additional snacks or drinks for that day and review your total daily cost.

Save & Review: Tap Finish Day to save your record, then visit View Expense from the home screen to inspect monthly totals or edit past entries.

🛠️ Built With

HTML5 — Semantic structure & inline PWA Web Manifest

CSS3 — Custom dark-mode theme, CSS variables, Grid/Flexbox layouts, and smooth animations

Vanilla JavaScript — State management, dynamic calendar rendering, and localStorage persistence
