# FINHOPE – Frontend Requirements

## 1. Overview
Single-page web application with a landing page and a six-module dashboard. Holographic neon theme, glassmorphism cards, interactive SVG charts, pop-ups, responsive layout.

## 2. Technology (as built)
| Area | Technology |
|---|---|
| Structure | HTML5 (semantic, single file) |
| Styling | CSS3: custom properties (theme tokens), grid, flexbox, media queries, keyframe animations, backdrop-filter |
| Logic | Vanilla JavaScript (ES2018+), no framework |
| Charts and mascots | Inline SVG, generated in JavaScript |
| Storage | Browser localStorage (key: finhope_v1) |
| Exports | Blob API; CSV generator; custom minimal PDF writer |
| Fonts | Times New Roman (system font, no download) |

## 3. Software requirements
- Browser: Chrome 90+, Edge 90+, Firefox 90+, Safari 14+, Android Chrome, iOS Safari 14+
- JavaScript enabled; localStorage enabled (not blocked by private mode)
- No installation or build step needed to run finhope.html

## 4. Hardware requirements
- Any device with a modern browser: smartphone, tablet, laptop, desktop
- Minimum 2 GB RAM, 320 px minimum screen width

## 5. Functional requirements
1. Landing page: centred FINHOPE title, headline, description, START NOW button leading to the dashboard.
2. Navigation: collapsible desktop sidebar, slide-out mobile menu, six modules, top bar with search, notifications, profile and three-dot menu (Profile, Settings, Help & Support, About, Logout).
3. Dashboard: total balance, income, expenses, savings; monthly overview, spending analysis, cash flow, recent transactions, savings progress, health score, savings challenge, insights, activity timeline.
4. Income Management: add, edit, delete; categories (Salary, Business, Freelancing, Investments, Other Income); search; category and date filters; monthly summary.
5. Expense Management: add, edit, delete; categories (Food, Shopping, Transport, Education, Bills, Entertainment, Healthcare, Others); daily and monthly tracking; spending analysis.
6. Budget Planner: overall and category monthly budgets; progress, remaining amount, percentage; alerts at 80 percent and 100 percent.
7. Savings Goals: create, edit, delete, add money; progress rings; celebration pop-up with confetti at 100 percent.
8. Financial Reports: monthly or yearly grouping, date range filter, income vs expense, savings report, category report, PDF and CSV export.
9. Pop-ups: welcome (once), daily tip (once per day), add income/expense, budget alert, savings success, notification centre, logout confirmation, profile, settings, help, about.
10. Settings: currency, dark mode, daily-tip toggle, budget-alert toggle, remove demo data, erase all data.
11. Validation: required title, amount greater than 0, valid category and date, valid email, goal target greater than 0.
12. Demo data is labelled DEMO DATA and can be removed.

## 6. Non-functional requirements
- Responsive on phones, tablets, laptops and desktops; no horizontal scrolling
- Accessibility: labels on inputs and icon buttons, Escape closes pop-ups, reduced-motion support
- Performance: single file with no external assets
- Privacy: all financial data stays in the user's browser
- Security: user text is HTML-escaped before display; CSV export neutralises formula injection

## 7. Data model (localStorage JSON)
- tx[]: id, type (income|expense), title, amt, cat, date, desc, demo
- budgets{}: category (or ALL) to monthly limit
- goals[]: id, name, target, saved, demo
- profile: name, email, avatar
- settings: currency, dark, tips, notif; welcomed, tipDay; activity log

## 8. Known limitations
- Data is per browser and per device; clearing browser data erases it
- No login and no cross-device sync (see backend requirements)
