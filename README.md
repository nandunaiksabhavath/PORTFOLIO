# Nandu Naik Sabhavath — Full Stack Developer Portfolio
React + TypeScript + Vite + Tailwind CSS + Framer Motion. Custom CSS implements mesh gradients, glass cards, tilt, particles, animated borders, typing reveal, cursor halo and responsive layouts. Theme preference persists locally. Reduced motion follows OS preferences.

## Windows / VS Code
1. Install Node.js 22 LTS and VS Code. Extract the ZIP.
2. In VS Code choose File > Open Folder and select nandu-portfolio.
3. Open Terminal > New Terminal. Run `node -v`, `npm -v`, then `npm install`.
4. Run `npm run dev`. Open the localhost URL printed by Vite (usually http://localhost:5173). Keep terminal running; Ctrl+C stops it.
5. Run `npm run build` for TypeScript checking and production build; `npm run preview` serves the production output.
If PowerShell blocks npm.ps1, use Command Prompt as the terminal profile or run npm.cmd instead of npm.

## Customize before publishing
Edit src/data.ts: enter your public email, actual GitHub and LinkedIn URLs, and real project URLs. Blank links are intentionally hidden. Put your resume PDF in public/resume.pdf (create public folder) and set resume to '/resume.pdf'. The hero uses initials rather than an unprovided photo. Review project statuses and certification names for accuracy. Contact uses mailto and copy email, not a backend or a form submission service. No private contact details are published by default.

## GitHub
Create an empty repository named portfolio on GitHub. In the project terminal run:
```
git init
git add .
git commit -m "Create developer portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```
Replace YOUR_USERNAME with your real username. Install Git first if needed. Do not commit node_modules or secrets. Commit the generated package-lock.json after installation.

## Vercel
Sign in to Vercel, choose Add New > Project, import your GitHub repository, choose Vite framework, use npm run build and dist output directory, then Deploy. Use the URL Vercel provides. No server or environment variables required.

## Verification
Dependency installation was attempted in the creation environment but failed because the npm registry was unreachable. The build was attempted but could not run successfully without dependencies. No browser tests or deployment were performed. On your computer run npm install and npm run build. Check navigation at mobile width, project filters, theme persistence, keyboard focus, reduced motion, contact links and resume after configuration. Do not treat this as a verified production build until these checks pass.
