<div align="center">

# 🧮 Dark-Mode Web Calculator

**A sleek, responsive calculator with smooth button animations and full keyboard support built with HTML, CSS Grid, and JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[Features](#-features) • [Keyboard Shortcuts](#%EF%B8%8F-keyboard-shortcuts) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

This **Web Calculator** offers a crisp dark-mode interface (`#121212` / `#1e1e1e`) inspired by modern desktop calculators. It handles everyday arithmetic operations, percentages, decimals, backspace editing, and error recovery — usable effortlessly with either **mouse clicks** or **keyboard shortcuts**.

---

## ✨ Features

- ➕ **Core Arithmetic** — Addition (`+`), subtraction (`−`), multiplication (`×`), division (`÷`), percentage (`%`), and decimal numbers (`.`).
- ⌫ **Editing Controls** — Clear all (`C`) and delete the last character (`←` Backspace).
- ⌨️ **Full Keyboard Support** — Type expressions, evaluate with `Enter`, erase with `Backspace`, and reset with `Escape`.
- 🛡️ **Graceful Error Handling** — Invalid expressions display `"Error"` instead of breaking the interface.
- 🎨 **Modern Dark UI** — 4-column CSS Grid layout with a double-width `0` button, subtle hover transitions, and active press scale animation.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :---: | :--- |
| `0` – `9` | Enter digits |
| `+`, `-`, `*`, `/`, `.`, `%` | Enter operators or decimal point |
| `Enter` | Evaluate expression (`=`) |
| `Backspace` | Delete last character (`←`) |
| `Escape` | Clear display (`C`) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/satyananda-123/calculator.git
cd calculator
```

Open **`calculator.html`** directly in your browser — no build tools or dependencies required!

---

## 📁 Project Structure

```text
calculator/
├── calculator.html   # Calculator display & 4-column button markup
├── calculator.css    # Dark theme, CSS Grid & button press animations
├── calculator.js     # Arithmetic evaluation, editing & keyboard listeners
└── README.md         # Project documentation
```

---

## 💡 Ideas for Future Enhancement

- Replace `eval()` with a safe mathematical expression parser and support multiple `%` tokens per expression.
- Add a calculation history panel and Light/Dark theme toggle.
- Add scientific operations (square root, exponent, parentheses).

---

## 👨‍💻 Author

**Satyananda Sahoo** — [@satyananda-123](https://github.com/satyananda-123)

<div align="center">

⭐ *If you like this clean dark-mode calculator, give it a star!*

</div>
