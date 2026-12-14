A funny graduation tribute website for my bestie, with a typing terminal, confetti, a certificate button, a photo gallery and a message wall saved in a database.
# 🎓 Farouq's Graduation Site

A funny one-page tribute website celebrating Farouq (Omeiza) Yakubu's BSc in Computer Science. I built it as a gift for my bestie, and it's my first project with a real database.

**Live site:** https://aliyuohita2-ai.github.io/A-congratulation-site-for-my-bestie/

## What's on the page

- **Terminal intro:** types out jokes about errors and Stack Overflow, then shows "Build succeeded".
- **Confetti:** fires when the headline appears.
- **Certificate button:** a joke download button (or a real certificate download once it's ready).
- **Journey timeline:** funny moments from the degree.
- **Message wall:** visitors leave a message, and it is saved so everyone can see it.
- **Emoji buttons:** tap to add emojis to a message.
- **Photo gallery:** pictures from graduation.

## Built with

- HTML for the structure
- CSS for the navy and gold styling
- JavaScript for the typing effect, the form and the confetti
- [Supabase](https://supabase.com) for saving and loading messages
- [canvas-confetti](https://github.com/catdad/canvas-confetti) for the confetti

## How to run it on your computer

1. Download or clone this repository.
2. Open `index.html` in your browser.

## How the message wall works

Messages are saved in a Supabase table called `messages` (name, message and time). Row Level Security rules let visitors **read** and **add** messages only. Nobody can edit or delete from the website.

To use your own database, create a Supabase project, make the `messages` table, and replace `SUPABASE_URL` and `SUPABASE_KEY` in `index.html` with your own project URL and **publishable** key.

> Never put a secret or service_role key in this file.

## Folder structure

```
farouq-graduation/
├── index.html
├── photos/
│   ├── photo1.jpg
│   └── ...
└── README.md
```

## What I learned

- How a page is built with HTML, CSS and JavaScript
- How to save and load data with a database
- How database permissions work (row level security and grants)
- How to publish a site with GitHub Pages

## Author

Built by **Aliyu Abdullahi**
- GitHub: [ABDULEDU-svg](https://github.com/ABDULEDU-svg)
- LinkedIn: [Aliyu Abdullahi](https://www.linkedin.com/in/aliyu-abdullahi-124166434)

Congratulations, Farouq! 🎉
