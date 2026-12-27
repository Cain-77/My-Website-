Cain's portfolio: https://cain77.pages.dev/

## Local preview and routes

This is a static site. Serve the repository root with a local static server to preview it. Cloudflare Pages uses `_redirects` to serve the app shell at `/dev` and `/music`; client-side navigation keeps the audio player alive while switching sections.

The Developer page reads public Project Ray repository stats and recent commits from the GitHub REST API. GitHub's unauthenticated rate limit applies. Portfolio Edge Sandbox currently has no linked public repository.

## Publishing music

Put audio previews that you own in the repository (for example, `music/track-name.mp3`) and add an entry to `trackList` in `index.html` with:

```js
{
    title: "Track title",
    src: "/music/track-name.mp3",
    genre: "Ambient",
    mood: "Reflective",
    bpm: 90,
    key: "A minor",
    daw: "Your DAW",
    plugins: "Plugin names",
    licensing: "Available for game/video licensing",
    stems: [{ label: "Drums", src: "/music/track-name-drums.mp3" }]
}
```

Only list accurate credits, metadata, and licensing terms. The filters, embedded player, and Web Audio API visualizer use these entries.

## Cloudflare Pages setup

1. In Cloudflare, create a Pages project and connect this GitHub repository. Set the production branch to `main`; this is a static site, so the build command can be empty and the output directory can be `/`.
2. Confirm `https://cain77.pages.dev/dev` and `/music` load after deployment.
3. In the Pages project, enable Web Analytics and follow its dashboard-provided snippet/configuration steps. Analytics cannot be enabled from repository code without the site's Cloudflare-provided token.
4. The contact form currently prepares an email in the visitor's default mail app. For server-delivered submissions, create a Web3Forms or Formspree endpoint, then configure its access key/endpoint in the form before advertising it as a hosted form.
