## 📝 FillMentor


* Developed a Chrome Extension that automates form filling and email drafting using a single user prompt.
* Integrated content scripts and background scripts to interact with web pages and capture user input dynamically.
* Implemented AI-powered prompt handling to auto-generate accurate responses for form fields and emails.
* Designed a user-friendly interface for entering prompts and managing extension settings.
* Utilized Chrome Storage API for persisting user preferences and backend URL configurations.
* Ensured cross-site compatibility by handling various form structures across multiple websites.
* Optimized performance with efficient DOM parsing and input mapping techniques.
* Packaged and tested the extension for deployment on the Chrome Web Store.

## 📁 Directory Structure

```
.
├── README.md
├── backend/
│   ├── .env
│   ├── .env.example
│   ├── index.js
│   ├── package-lock.json
│   ├── package.json
├── Frontend/
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── eslint.config.js
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── vite.config.js
│   ├── public/
│   │   └── background.js
│   │   └── manifest.json
│   └── src/
│       ├── App.css
│       ├── App.jsx
│       ├── content.css
│       ├── content.js
│       ├── index.css
│       ├── main.jsx

```

## 🛠️ Installation Steps:

<p>1. Clone Repository</p>

```
git clone https://github.com/Aditya122221/FillMentor
```

<p>2. Frontend Installation</p>

```
cd Frontend
```
```
npm install
```

<p>3. Backend Installation</p>

```
cd Backend
```
```
npm install
```

<p>4. .env Set up</p>
Create .env file in both Frontend and Backend directory and follow the .env.example file to setup the .env file

## 🛠️ Technologies Used

*   <strong>Frontend:</strong> React JS, CSS
*   <strong>Backend:</strong> Express, Node JS
*   <strong>Deployment:</strong> Render