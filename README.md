# Personal Portfolio Website

> BTech first-year portfolio project • Project 1/20

A responsive personal portfolio with profile, skills, education, projects and contact form.

## Features
- About me
- Skills and education
- Project showcase
- Contact form validation

## Tech stack
- HTML5, CSS3 and vanilla JavaScript
- Git and GitHub
- AWS deployment target: S3 / GitHub Pages
- Browser APIs and local demo data

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For the weather project, use an internet connection for the public weather API.


## Project structure
```text
personal-portfolio-website/
├── index.html
├── style.css
├── project-data.js
├── script.js

└── README.md
```

## AWS deployment notes
- **S3 / GitHub Pages** is the intended learning deployment path.
- Static projects can be hosted on Amazon S3 static website hosting or GitHub Pages.
- For EC2 projects, use a Linux instance and Nginx/Node.js as appropriate. Restrict SSH to your own IP.
- For RDS, keep the database private and allow access only from the application security group.
- Never commit `.env`, credentials, private keys, student personal data or real passwords.

## Limitations and next steps
- This is an educational demo. Replace sample content with your own original data and screenshots.
- Forms that say “demo” or “validated” do not store data unless a backend is connected.
- Add authentication, server-side validation, tests and production error handling before real-world use.
- Add screenshots to a `screenshots/` folder and embed them here before presenting the project.

## GitHub upload
```bash
git init
git add .
git commit -m "Initial commit: personal-portfolio-website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/personal-portfolio-website.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.
