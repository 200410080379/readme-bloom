# ReadmeBloom

Turn a project name or logo into a **three-second particle GIF** for your GitHub README. All rendering and encoding happen in your browser.

**[Try it in your browser](https://200410080379.github.io/readme-bloom/)** · [Download offline HTML](https://github.com/200410080379/readme-bloom/releases/latest/download/ReadmeBloom.html) · [简体中文](README.zh-CN.md)

| Scatter | Ripple | Flip |
| :---: | :---: | :---: |
| ![ReadmeBloom disperses into a spiral of blue particles](examples/readme-bloom-scatter-small.gif) | ![The characters 星海 ripple in warm orange](examples/readme-bloom-ripple-small.gif) | ![A mint rosette turns in space](examples/readme-bloom-flip-small.gif) |

Try the [blue wordmark](https://200410080379.github.io/readme-bloom/#text=ReadmeBloom&motion=scatter&palette=aurora&mark=1) or the [orange wave](https://200410080379.github.io/readme-bloom/#text=%E6%98%9F%E6%B5%B7&motion=ripple&palette=sunset&mark=0). For the third example, drop [this PNG](examples/rosette.png) into the editor and choose **Flip** and **Mint**.

## Make your first loop

1. [Open the editor](https://200410080379.github.io/readme-bloom/) or [download the HTML file](https://github.com/200410080379/readme-bloom/releases/latest/download/ReadmeBloom.html) and open it locally. No install, account, or API key is required.
2. Type a short name or drop a PNG, JPG, or WebP into the editor. Choose a motion, palette, and intensity.
3. Select **Preview README** to see the encoded GIF, its file size, and its appearance on light and dark backgrounds.
4. Choose **Download GIF** and **Copy Markdown**. Put the GIF beside your README, paste the line, and commit both files.

For the default sample, the generated line is

```md
![Bloom](./readme-bloom-scatter-small.gif)
```

If you rename the file or move it into an assets folder, update the path in the Markdown. If clipboard access is unavailable, the editor selects the text for manual copying.

## Pick a size

| Export | Dimensions | Frames | Best for |
| --- | --- | --- | --- |
| Small GIF | 400 × 225 | 45 at 15 fps | Profile pages and small embeds |
| Standard | 640 × 360 | 60 at 20 fps | Wider project headers |

Both exports loop for three seconds and have an opaque background. File size varies with the shape and motion. The three small examples above range from 314 to 655 KiB.

## Input and privacy

- Short names are easiest to read. The input fits up to 20 UTF-16 code units. Fonts come from your device, so glyphs can vary across systems.
- Images are converted to a silhouette and recolored. A transparent PNG or a high-contrast mark on a flat background works best. The file limit is 12 MiB and 32 megapixels.
- The editor runs offline. It does not send your text or images to a server. If your system requests reduced motion, the editor starts paused. Exported GIFs still animate.
- On a hosted copy, **Share preset** puts the current text and settings in the URL fragment. Anyone with the link can read the text. The option is hidden for local files and uploaded images.

## How it works

Canvas rasterizes the input into a mask. A seeded sampler places particles inside it. The renderer transforms the particles in depth and writes directly to a 64-color indexed buffer. The GIF writer marks unchanged pixels as transparent and compresses each frame with LZW.

All runtime code is in [index.html](index.html). To host a copy, serve that file from a static site such as GitHub Pages. With Node.js 20 or newer, the optional encoder test runs without installing packages.

```sh
node --test tests/gif.test.cjs
```

The test decodes generated frames independently and checks timing, pixel values, unchanged frames, and dictionary resets.

If a logo loses detail, share a minimal example you have permission to post, your browser version, and the export settings in an issue.
