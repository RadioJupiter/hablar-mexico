# Hablar México

A course in **spoken Mexican Spanish** for an adult English speaker. The aim is conversation you can use in Mexico, from first greetings through intermediate work, a complete advanced stage, and the first expert units: a longer story with full control of the past, when informal language is welcome, a professional or personal discussion without English, keeping up at natural speed, and one conversation that changes register. It is not a translation-drill app, and it is not a course in the Spanish of Spain.

This repository holds the completed beginner arc (Units 1–12), three beginner-plus units (13–15), the completed intermediate stage (Units 16–24), the completed advanced stage (Units 25–36), and the first expert block (Units 37–42). The expert stage as a whole is not marked complete; more expert work may follow.

## How to study

Open `docs/index.html` in a browser, or serve the `docs/` folder locally. Each unit teaches first, then gives a model conversation you can listen to, a list of reusable chunks, pronunciation notes, shadowing, a role-play with your lines left blank, and a short check that mirrors the unit. Print the one-page review sheet after you finish.

The Listen button reads explanations in English and model conversations in Spanish. It prefers a Mexican voice (`es-MX`) when the browser has one, and falls back to another Spanish voice. Hear buttons play individual chunks. There is no account, and nothing is sent to a server.

## Building

```
pip install -r requirements.txt
python3 build.py         # writes docs/
python3 check_links.py   # every internal link and anchor
python3 render_pdfs.py   # Letter-size PDFs of the review sheets
```

`docs/` is committed, so the site can be opened without a build step.

## Mexican Spanish in this course

- Plural *you* is *ustedes*, never *vosotros*.
- *Tú* and *usted* are both taught, with guidance on when each is the safer choice.
- High-frequency Mexican expressions are included only when a reputable source records them, and they are labeled informal when they are informal.

See [SOURCES.md](SOURCES.md) for the dictionaries behind those choices.
