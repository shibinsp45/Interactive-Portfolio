# Shibin SP, product designer

An interactive portfolio set inside a small 3D room. You can look around the room, use the objects on the desk and open the case studies from the studio.

## What you can do in the room

- **Studio and case studies:** the main stop, with Shibin's projects.
- **Walk around:** drag to look and double-click to move closer to the door or window. On phones and tablets there is a 360° view.
- **Sit at the desk:** click the chair to sit facing the monitor. Step, scroll or press Esc to get up.
- **Things to do:** a menu of small activities: lofi music, the phone, the window view, a memory game with the desk objects and more.
- **Drinks:** click the glass to choose chai or coffee (made step by step in the kitchen) or something cold from the fridge.
- **Notebook:** swipe or drag to turn the pages.
- **Day and night:** the room's lighting follows the time of day.

The page respects your system's reduced-motion setting, nothing plays sound until you start it, and you can get around with a keyboard or by touch.

## Files

```
index.html   the whole site: room, renderer, interactions and case studies
img/         case study images, the memory game image and the 360° view images
.nojekyll    tells GitHub Pages to serve the files as they are
```

There's no build step and nothing to install.

## Run it on your computer

Use a small local web server. If you open `index.html` by double-clicking it, the browser blocks some images and the 360° view won't load.

```bash
cd shibin-portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Put it online with GitHub Pages

1. Create a new repository on GitHub.
2. Upload everything in this folder to it: `index.html`, the `img` folder, `README.md` and `.nojekyll`. You can drag them onto the repository page, or push them with git.
3. In the repository, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder. Save.
4. After a minute or two, the site appears at `https://<your-username>.github.io/<repository-name>/`.

`index.html` is about 10 MB. That's within GitHub's file size limits, and git won't need Git LFS for it.

## Credits

- The 3D room, its baked lighting and the WebGL renderer come from **"Lit Room" by @felix**, an artifact on claude.ai. This portfolio is built on top of that work.
- The portfolio content, case studies and the added interactions are by Shibin SP.
- The music is played by a synth in the browser. There are no samples or recordings.
- Built with help from Claude.

Before you make this repository public, check that you have permission to share the "Lit Room" room and renderer, and keep the credit above.
