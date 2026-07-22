# Foliox

An AI-powered portfolio generator that creates beautiful developer portfolios from any GitHub profile. It fetches your projects, generates AI-written content, and builds a responsive portfolio ready to share.

Live : https://www.foliox.site/

## ✨ Features

* Generate portfolios from any GitHub username
* AI-generated bio, summaries, and project highlights
* GitHub GraphQL integration
* Custom portfolio URLs
* Live project screenshots
* Smart caching for faster responses
* SEO-friendly pages
* Responsive design with dark mode

## 🛠 Tech Stack

**Next.js · React · TypeScript · Tailwind CSS · Prisma · PostgreSQL · Groq AI · GitHub GraphQL API · Shadcn/UI**

## 🚀 Getting Started

```bash
git clone git@github.com:Nova-cmd-oss/foliox.git
cd foliox
npm install
cp .env.example .env.local
npx prisma migrate dev
npm run dev
```

Open **http://localhost:3000** in your browser.

## 📁 Project Structure

```text
app/
components/
lib/
prisma/
public/
types/
```

## 🤝 Contributing

Contributions are always welcome! Feel free to open an issue or submit a pull request.

## 📄 License

This project is licensed under the GPL-3.0 License.
