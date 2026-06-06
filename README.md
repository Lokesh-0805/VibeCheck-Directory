# Dynamic User Search App 🔍

A lightweight, real-time user directory application built to practice core front-end web development concepts. This project dynamically renders user profile cards and features a live search functionality that filters users by name as you type.

## ✨ Features

* **Real-time Search:** Filters the user list instantly based on the text inputted in the search bar.
* **Dynamic DOM Manipulation:** User cards are generated and injected into the HTML entirely via JavaScript, keeping the raw HTML clean.
* **Advanced CSS Styling:** Utilizes CSS `mask-image` and `filter: blur()` to create a beautiful, frosted-glass gradient overlay on the profile images.
* **Responsive Layout:** Uses Tailwind CSS alongside custom styling to maintain a clean, centered interface.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure.
* **CSS3:** Custom styling for the card animations/masks, plus **Tailwind CSS** (via CDN) for rapid layout structuring.
* **Vanilla JavaScript (ES6+):** Array methods (`filter`, `forEach`, `startsWith`), event listeners (`input`), and DOM creation (`createElement`, `appendChild`).

## 🚀 What I Learned

As my first web development project, building this helped me solidify my understanding of:
1. **JavaScript Array Methods:** How to effectively use `.filter()` and `.forEach()` to manage and display data.
2. **Event Handling:** Attaching an `input` event listener to create a live, interactive user experience without needing a "submit" button.
3. **The DOM API:** Creating complex HTML structures (divs, images, text) purely through JavaScript and appending them to the webpage.
4. **CSS Masking:** Applying `-webkit-mask-image` with linear gradients to smoothly blend blurred elements with sharp images.

## 💻 How to Run Locally

Since this project uses plain HTML, CSS, and JS, no build tools or package managers are required!

1. Clone this repository:
   ```bash
   git clone [https://github.com/Lokesh-0805/VibeCheck-Directory.git]