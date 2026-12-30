Cain's portfolio: https://cain77.pages.dev/

## Local preview and routes

This is a static site. Serve the repository root with a local static server to preview it. Cloudflare Pages uses `_redirects` to serve the app shell at `/dev` and `/music`; client-side navigation keeps the audio player alive while switching sections.

The Developer page reads public Project Ray repository stats and recent commits from the GitHub REST API. 

## Publishing music

Put audio previews that i own  in the repository (for example, `music/track-name.mp3`) and add an entry to `trackList` in `index.html` with:

```js
{
    title: "Track title",
    src: "/music/track-name.mp3",
    genre: "Ambient",
    mood: "Reflective",
    bpm: 90,
    key: "A minor",
    daw: "Fl Studio",
    }
```

Only list accurate credits, metadata, and licensing terms. The filters, embedded player, and Web Audio API visualizer use these entries.

