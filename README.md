# Password Manager

A simple, lightweight, client-side web application designed to help you store and manage your website credentials in one place.

## Features

- **Add Credentials:** Easily save new entries with a website, username, and password.
- **View Saved Passwords:** Displays all stored credentials in a clean, organized table.
- **Masked Passwords:** Keeps passwords hidden (`***********`) in the UI for basic privacy.
- **One-Click Copy:** Copy websites, usernames, or passwords directly to your clipboard using the copy icons.
- **Delete Entries:** Remove outdated or unwanted credentials with a single click.

## Tech Stack

- **HTML5:** Structure of the web application and forms.
- **CSS3:** Styling, layout, navigation bar, and table formatting.
- **JavaScript (Vanilla JS):** Dynamic table rendering, clipboard copy functionality, and credential management (using browser `localStorage`).

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd your-repo-name
   ```
3. **Run the application:**
   Open `index.html` directly in your web browser.

## Security Note

This project is built for learning and demonstration purposes. Because it runs entirely on the client side without encryption, it is **not** recommended for storing sensitive or real-world passwords.