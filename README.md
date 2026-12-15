# Michel Habre — Portfolio

Computer Science student at Concordia University in Montréal, interested in AI and building software that solves everyday problems.

[Live portfolio](https://michel-habre-portfolio.michel308.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/michel-habre-71bb3a327/) · [LeetCode](https://leetcode.com/u/Michel_Habre) · [Email](mailto:michhabre@gmail.com)

## Featured projects

- **Stealth AI Startup** — A private research project building a modular Python engine for simulation and decision-making.
- **Course-Cracker AI** — Turns university notes into interactive practice with AI-generated explanations.
- **Vitalyn Chatbot** — A conversational assistant prototype.

## Built with

HTML, CSS, and vanilla JavaScript. The site is buildless, with deployment files in [0mdist/[0m and a Vercel config at the repository root.

It includes direct [0m/home/[0m, [0m/about/[0m, and [0m/projects/[0m routes, responsive layouts, light and dark themes, an interactive terminal, and a downloadable resume.

## Run locally


git clone https://github.com/MichelHabre/michel-habre-portfolio.git
cd michel-habre-portfolio
python3 -m http.server 8000 --directory dist

Then visit http://localhost:8000.

## Deploy

Import this repository into Vercel. It is configured to serve the static site from [0mdist/[0m. Pushes to the production branch will deploy updates automatically.
