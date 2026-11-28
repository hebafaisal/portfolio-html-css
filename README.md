# Heba Faisal — Portfolio

My personal portfolio website, in Arabic and English.

## The challenge

I set myself a challenge: rebuild my personal website, [hebaalsharif.space](https://www.hebaalsharif.space/), using only HTML and CSS.

That means no JavaScript, no frameworks and no build step. The menu, the animations, the "show more" button and the project pop-ups all work with CSS alone.

## Open it

Double-click `index.html` to open it in your browser. You don't need a server.

- `index.html` is the Arabic page (right-to-left).
- `en.html` is the English page.

## Features

- **Two languages:** switch between Arabic and English from the navbar.
- **Falling skill badges:** the skill tags at the top drop in when the page loads.
- **Counting stats:** the numbers count up from zero.
- **Project folders:** hover over a folder and it opens. Click it to see the project details.
- **Mobile menu and "show more" button:** these are built with CSS only.
- **Blog postcards:** one postcard for each blog topic, shown under a "Coming soon" message for now.
- **Scroll reveal:** sections fade in as you scroll.
- **Reduced motion:** if your device is set to reduce motion, all animations turn off.

## Folder structure

```
portfolio-html/
├── index.html          Arabic page
├── en.html             English page
├── css/
│   ├── base.css        fonts, colours, shared styles
│   ├── nav.css         navbar and mobile menu
│   ├── hero.css        name, skill badges, stats
│   ├── projects.css    project folders and pop-ups
│   ├── blog.css        blog section
│   └── footer.css      contact section
├── fonts/              Zain and IBM Plex Sans Arabic
└── images/             logo, folder drawing, footer background
```

### Add a project

1. **Add a folder:** in the `projects-row` section, copy one `folder-card` line. Change its `href` (for example `#p-myproject`) and its title.
2. **Add the pop-up:** at the bottom of the page, copy one `<div class="modal" ...>` block. Set its `id` to the same name (`p-myproject`), then fill in the title, role, description, tags and link.

On phones only the first 4 folders show. The rest appear when you tap "show more".

### The blog

The blog is not live yet. It shows four blurred postcards behind a "Coming soon" message. Each postcard is one blog topic:

| Postcard | Topic | Class |
|---|---|---|
| Backend | backend development
| Quality | software quality assurance
| Art | my art
| Milestones | my achievements 

- **Post count:** the small number on a postcard is how many posts that topic has. To change it, edit the `<span class="postcard-count">` inside that postcard. A postcard with no posts has no count, like Backend.

### Change colours

The colours are at the top of [css/base.css](css/base.css), under `:root`.

## Fonts

- [Zain](https://fonts.google.com/specimen/Zain)
- [IBM Plex Sans Arabic](https://fonts.google.com/specimen/IBM+Plex+Sans+Arabic)
