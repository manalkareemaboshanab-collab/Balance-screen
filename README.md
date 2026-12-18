# Balance Time — HTML, CSS & JavaScript only

This version uses **only HTML, CSS and vanilla JavaScript**. There is no PHP, Node.js, database server, framework or backend.

## Run it
1. Extract the ZIP file.
2. Open the `balance-time-static` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. The site works as a static website.

## Features
- Responsive home page and age groups (3–5, 6–7, 8–10)
- Parent demo registration and login
- Child profile (nickname, age and interest)
- Memory Match game
- Math Challenge game
- Color Match game
- Offline activities (reading, drawing, sports, family time, nature)
- Manual screen-time tracker
- Points and reward history
- Parent dashboard and goals
- Local demo admin page with account removal
- Data saved in browser localStorage

## Demo admin
- Email: `admin@balancetime.demo`
- Password: `balance123`

## Important limitations of a frontend-only project
- Registration, login and records are stored in the **current browser only**. They are not shared between different devices or visitors.
- This is a demonstration login, not secure production authentication. Do not use real passwords or sensitive children's data.
- Real email delivery, password reset, email verification, Google/Apple login and push notifications require a server or an external service.
- Screen time is entered manually; the website cannot read device usage by itself.
- Publishing the folder on GitHub Pages or another static host gives you a public link, but each visitor's local data remains private to their own browser.
- For real use with children, add guardian consent, a privacy notice, HTTPS and a properly secured backend.

## Publish a shareable link
Upload the extracted project files to a GitHub repository, then enable GitHub Pages in the repository's Settings → Pages. Choose the branch and root folder. GitHub will provide a public website URL after deployment.
