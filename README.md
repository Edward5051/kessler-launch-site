# KESSLER

A launch site for a made-up co-op extraction shooter, set aboard a derelict space station. Your scroll flies the camera down the main corridor.

**Live site: [game-launch-site.vercel.app](https://game-launch-site.vercel.app)**

The game, the studio and the station are fictional. The wishlist button only opens the Steam home page.

## What's on the page

- **Hero:** a corridor shot made of 120 still frames, drawn to a canvas. It drifts on its own until you scroll, then your scroll position drives the camera.
- **Operatives:** four playable characters. Hover a name to bring up their clip, and move the cursor sideways to turn them.
- **The station:** a pinned section that scrolls sideways through three locations, with captions that type themselves out.
- **Wishlist:** the closing line and call to action.

Touch screens get a still hero image, and each operative's clip plays once as you reach it. With reduced motion turned on, the smooth scrolling, pinned sections and custom cursor are switched off.

## Built with

- [Vite](https://vite.dev)
- [GSAP](https://gsap.com) and ScrollTrigger for the scroll-driven animation
- [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling
- Plain HTML, CSS and JavaScript, with no framework

## Run it locally

```bash
npm install
npm run dev
```

To build and preview the production version:

```bash
npm run build
npm run preview
```

## Where things are

| Path | What it does |
| --- | --- |
| `index.html` | All the page content and copy |
| `src/main.js` | Sets up smooth scrolling and starts each section |
| `src/hero.js` | Loads the frames and ties them to scroll |
| `src/operatives.js` | Character select and hover control |
| `src/tour.js` | The sideways station tour |
| `src/close.js` | The closing reveal |
| `src/cursor.js` | The custom crosshair cursor |
| `src/style.css` | All the styles |
| `public/frames/` | The 120 hero frames |
| `public/media/` | Video clips, hero poster and grain texture |
