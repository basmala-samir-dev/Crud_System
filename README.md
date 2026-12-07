# CRUD System — Product Inventory Manager

A single-page product manager built with plain JavaScript. Everything runs in the browser: add products, edit them, delete them, search them, and watch the totals update as you type. The whole interface is in Arabic and laid out right-to-left.

**Live demo:** https://crud-system-swart.vercel.app

## Features
- **Live total per piece:** `(price + taxes + ads) - discount`, recalculated on every keystroke
- **Add products in bulk:** a quantity field creates that many rows in one go
- **Edit in place:** any row loads back into the form, the button switches to update, and a cancel button restores the form
- **Delete one / delete all** with confirmation dialogs
- **Live search**, switchable between product name and category
- **KPI cards:** total products, total inventory value, number of categories
- **CSV export** with Arabic headers and a UTF-8 BOM so Excel opens it correctly
- **Dark / light theme** toggle, remembered between visits
- **Persistence:** products and theme are stored in `localStorage`
- Toast notifications and an empty state when there is nothing to show

## Tech stack
- HTML5 (Arabic, `dir="rtl"`)
- CSS3: custom properties for both themes, grid, flexbox, transitions, a slide-up animation, one media query for screens under 768px
- Vanilla JavaScript (ES6): DOM APIs, array methods, `localStorage`, Blob/CSV download
- Cairo font from Google Fonts
- No framework, no package manager, no build step

## Run it locally
```bash
git clone https://github.com/basmala-samir-dev/Crud_System.git
```
Open `index.html` (inside the `Crud System` folder) in your browser, or serve the folder with `python3 -m http.server 8000`.

## Project structure
```
Crud System/
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## What I'd do next
- Escape product names before rendering them with `innerHTML`
- Add a small chart for inventory value by category
- Split the JS into modules (state, render, storage)
