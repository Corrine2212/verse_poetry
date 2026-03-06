# Verse — A Poetry App
*A dark, literary web app for discovering, writing, and collecting poetry.*

---

## What Is Verse?

Verse is a mobile-friendly web app built in a single HTML file. It uses the Claude AI API to power its writing assistant, rhyme finder, and poem analysis tools. No login required, no data sent to any server — everything lives in your browser session.

The app has five sections: **Discover**, **Forms**, **Write**, **Rhyme**, and **Saved**.

---

## Current Features

### Discover
- A curated library of poems from well-known and indie poets
- A **Poem of the Day** displayed on the hero banner
- Filter poems by mood and style: Classic, Indie, Love, Nature, Grief, Haiku
- Tap any poem card to read the full poem in a modal reader
- Each poem includes a **poet biography**
- Heart button on every card and in the reader modal to save poems to your anthology

### Forms — Poetic Structures Guide
Tap any form to expand its full guide, including:
- Structure and syllable rules
- A list of craft notes
- A real example from a famous poet
- A direct link to start writing that form

Covered forms: **Haiku, Sonnet, Villanelle, Limerick, Free Verse, Ode**

### Write
- A full drafting workspace with a typewriter-style editor
- Choose a **poem form** (Haiku, Sonnet, Limerick, etc.) to write in
- Choose a **poet style** to write in the voice of (Sylvia Plath, Pablo Neruda, Emily Dickinson, Rumi, Langston Hughes)
- **Analyse & Improve** — AI reads your draft and gives feedback on rhythm, imagery, flow, and emotional impact
- **Continue →** — AI writes the next 4–6 lines in your voice
- Save your poem directly to your anthology with the heart button

### Rhyme & Sound
- Type any word to get **perfect**, **near**, and **slant** rhymes via AI
- Tap a rhyme word to copy it to clipboard
- A **syllable counter** — type any line and get an instant syllable count (essential for haiku and sonnets)

### Saved — Your Anthology
- All saved poems in one place, split into **Saved from Discover** and **My Writing**
- Remove any poem with a single tap
- **Export your full anthology** in three formats:
  - **TXT** — plain text file, cleanly formatted
  - **XLSX** — spreadsheet with title, poet, year, type, genre, and full poem text
  - **PDF** — opens a beautifully typeset print view, then triggers your browser's print/save-as-PDF

---

## How to Use

1. Open `poetry-app.html` in any modern web browser
2. The app works immediately — no setup needed
3. AI features (Write, Rhyme) call the Claude API through your Claude.ai session
4. Everything resets when you close the tab (poems are not yet persisted between sessions — see roadmap below)

---

## Ideas & Features to Add

These are roughly ordered from quick wins to bigger builds.

### Quick Wins

- **Persistent storage** — save your anthology to `localStorage` so it survives closing the tab
- **Search bar** — search poems by title, poet, or keyword across the Discover library
- **More poems** — expand the library with more classic and indie poets; add pagination or lazy loading
- **Dark/light mode toggle** — offer a clean light mode for daytime reading
- **Font size control** — accessibility option for the poem reader
- **Read aloud** — use the Web Speech API to read any poem aloud, line by line
- **Copy poem to clipboard** — one-tap copy from the reader modal
- **Poem of the Day rotation** — cycle through poems daily using the date as a seed

### Writing Tools

- **Thesaurus / word mood tool** — enter a word and get alternatives sorted by emotional tone (melancholy, joyful, tense) rather than just meaning
- **Line-by-line syllable check** — paste a haiku or sonnet and get syllable counts per line highlighted inline
- **Rhyme scheme detector** — paste a poem and the app labels the rhyme scheme (ABAB, AABB, etc.) automatically
- **Poem title generator** — describe your poem in a sentence, get five possible title suggestions from the AI
- **Write from a prompt** — a daily writing prompt (object, image, first line) to spark a new poem
- **Version history** — save multiple drafts of the same poem and compare them
- **Word count and line count** — live stats shown under the writing area

### Discovery & Library

- **Poet profiles page** — a dedicated page for each poet with bio, list of their poems in the app, and links to external resources
- **More filter options** — filter by decade, country of origin, gender, or length (short / long)
- **Themed collections** — curated sets like "Poems for Grief", "Love Poems", "Poems About Cities", "Poems Under 10 Lines"
- **Random poem button** — one tap to load a random poem from the library
- **Related poems** — at the bottom of each poem reader, suggest two or three thematically similar poems
- **External poem search** — connect to the PoetryDB API (free, public) to search thousands of real poems beyond the built-in library

### Social & Sharing

- **Poem card maker** — turn any poem into a shareable image with a decorative background, for Instagram or WhatsApp
- **Share as link** — encode a poem into a URL so you can send it to someone
- **Community wall** — an optional public board where users can post their own poems (would require a simple backend)
- **Writing challenges** — weekly prompts with a theme, shared on the community wall

### Personalisation

- **Custom collections** — let users create named folders within Saved (e.g. "Favourites", "For Mum", "Grief poems")
- **Tags on saved poems** — add your own personal tags to any saved poem
- **Annotations** — add private notes to a poem (like a marginalia feature)
- **Writing streaks** — track how many days in a row you've written something and show a streak counter
- **Stats page** — total poems read, words written, forms attempted, rhymes looked up

### Bigger Features

- **Notebook / journal mode** — a separate tab for free writing that is not poem-structured; a private daily journal
- **AI poem generation** — describe a scene or feeling, and the AI writes a complete poem for you in a chosen form
- **Poet style deep-dives** — tap a poet style in the Write page and get a full analysis of their techniques, favourite devices, typical themes, and example lines
- **Audio recordings** — embed or link to recordings of poets reading their own work
- **Progressive Web App (PWA)** — make Verse installable on a phone home screen and usable offline
- **Multi-language support** — poems in French, Spanish, Urdu, Arabic — with translations
- **Collaborative writing** — invite a friend to co-write a poem in real time (would require a backend)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, Vanilla JavaScript |
| Fonts | Playfair Display, EB Garamond, Courier Prime (Google Fonts) |
| AI | Claude API (claude-sonnet-4) via Anthropic |
| XLSX export | SheetJS (xlsx.full.min.js, via CDN) |
| PDF export | Browser print dialog (no library needed) |
| Hosting | Any static file host — or just open locally in a browser |

---

## Project Structure

```
poetry-app.html     — The entire app (single file)
README.md           — This document
```

Everything is self-contained in one HTML file. Styles, scripts, data, and markup are all inline. This makes it easy to share, open locally, or drop into any static host.

---

## Known Limitations

- Poems and saved anthology are lost when the tab is closed (no persistence yet)
- The syllable counter is approximate — English syllable rules have many exceptions
- AI features require an active Claude.ai session
- The built-in poem library is small — expanding it is one of the top roadmap items
- No backend means no user accounts, sync across devices, or community features

---

*Built with Claude. Designed for readers, writers, and anyone who believes a good poem is worth keeping.*
