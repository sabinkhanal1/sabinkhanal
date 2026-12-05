# Sabin Khanal — personal journal & portfolio

A responsive, multi-page personal portfolio for a web design and development student. Built as plain HTML, CSS and JavaScript so it can run directly on GitHub Pages with no build step or package install.

## Design system

| Part | Choice |
|---|---|
| Background | Warm ivory `#F6F5F0`; card surface `#FBFAF7` |
| Text | Ink `#1D211D`; secondary text `#77796F` |
| Accent | Muted olive `#566A4D`; pale olive surface `#E4E9DC` |
| Dark mode | Deep green-charcoal surfaces with light text and a softened olive accent |
| Type | Instrument Serif for display headings; DM Sans for body text and controls |
| Shape | Mostly square editorial image frames; 3–4 px card details; pill-shaped filters |
| Spacing | 8 px base rhythm, with fluid page gutters for smaller and larger screens |
| Controls | Dark filled primary button, outlined secondary link, quiet pill filters |

## Pages

- **Home** (`index.html`): introduction, portrait, selected journal posts and projects, skill marquee, and newsletter form.
- **Journal** (`blog/index.html`): searchable, filterable post grid with three-item pagination.
- **Post** (`blog/post.html?post=a-small-beginning`): title, author, cover, reading progress, rich text blocks, share action, related posts and local comments. The block renderer supports paragraphs, headings, quotes, photos and embedded video.
- **About** (`about/index.html`): story, education timeline, work experience, current studies, skills and interests.
- **Gallery** (`gallery/index.html`): masonry photo grid with category filters, lightbox, arrow keys and touch swipes.
- **Videos** (`videos/index.html`): thumbnail cards and modal playback for self-hosted MP4, YouTube and Vimeo.
- **Contact** (`contact/index.html`): contact details and an accessible form that opens a pre-filled email draft.
- **404** (`404.html`): branded not-found page for GitHub Pages.

## Project structure

```text
index.html
blog/             journal index and single-post template
about/            profile and CV-style page
gallery/          photo grid and lightbox
videos/           video library
contact/          contact form
assets/css/       design tokens, responsive styles and motion
assets/js/        editable content and site interactions
images/           existing profile and cover images from the repository
videos/           add self-hosted video files here
```

## Update your content

Edit `assets/js/content.js` to change your bio, email, social links, education, experience, skills, projects, journal entries, gallery photos and video cards. The current profile picture and cover reuse the repository's `images/profile.png` and `images/cover.jpg` files. Replace those with compressed WebP files if you have them, then update the `photo` and `cover` paths.

Each journal item has a unique `slug` and a `body` array. Use `p`, `h2`, `quote`, `image` and `video` block types. The post link is generated automatically. For a video block, set `media` to `{ kind: "youtube", id: "VIDEO_ID" }`, `{ kind: "vimeo", id: "VIDEO_ID" }` or `{ kind: "self", src: "videos/your-file.mp4" }`.

To add a gallery photo, add an object to `gallery` with `category`, `alt`, `image`, and optional `shape` (`normal`, `wide`, or `tall`). For a YouTube or Vimeo card, set its `kind` and `id` in `videos`. For a self-hosted card, place an MP4 under `videos/` and set `kind: "self"` plus `src`. The optional home hero video is set with `heroVideo`; leave it empty to use your portrait.

The included journal paragraphs and Unsplash images are editable starter material. Replace them with your own writing and photos before presenting the site as a finished CV. The contact form uses `mailto:`; newsletter sign-ups and comments are stored in the visitor's browser because this static site has no server-side service connected.

## Run locally

Open `index.html` directly or run a static server from the repository root, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. GitHub Pages can serve the site from the repository root. The existing `CNAME` and image files are retained.
