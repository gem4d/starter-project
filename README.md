# GEM4D Starter Project

A small static starter for loading a published GEM project from any website.

- Platform: [gem4d.com](https://gem4d.com)
- Demo site: [gem4d-demo.com](https://gem4d-demo.com)
- Documentation: [gem4d.com/documentation](https://gem4d.com/documentation)
- GitHub: [github.com/gem4d/starter-project](https://github.com/gem4d/starter-project)

## What This Starter Does

This project shows the simplest way to embed GEM into a normal HTML page:

1. Load the hosted GEM loader from the CDN.
2. Call `gem.init(projectKey)` with your project key.
3. Wait for `gem:boot-ready` before running scene-facing custom code.

GEM handles the canvas, runtime loading, scene configuration, published assets, and enabled features such as live avatars, chat, authentication, XR, UI, and scene audio.

## Quick Start

Open `index.html` and replace the placeholder project key:

```js
const GEM_PROJECT_KEY = "project-key-XXXXXXX-XXXX-XXXX-XXXXXXX";
```

Then open the file in a browser or host the folder from any static web server.

## Example API Usage

```js
gem.init(GEM_PROJECT_KEY).then(() => {
  window.addEventListener("gem:boot-ready", () => {
    console.log("GEM scene ready");

    // Play an uploaded sound by id.
    // gem.sound.play("sound-file-id");

    // Subscribe to a custom realtime event.
    // gem.autobahn.onReady().then(() => {
    //     gem.autobahn.subscribe("my-event", (data) => console.log(data));
    // });
  });
});
```
