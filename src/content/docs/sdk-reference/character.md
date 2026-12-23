---
title: Character.create()
description: Direct Character session options, methods, access and usage.
---

[Start with the integration guide](/guides/character/). Import `Character` from `@liforma/client`.

```ts
const speaker = await Character.create({
  projectId, characterId, container: '#speaker',
  fit: 'face', setId: null
});
speaker.on('started', () => {
  void speaker.speak('Ready.').catch(console.error);
});
```

## Options

| Option | Behaviour |
| --- | --- |
| `projectId`, `characterId` | Required public IDs. The Character must be enabled in the selected project. |
| `container` | CSS selector or HTMLElement. Omit to defer minting until `await speaker.attach({ container, fit })`. |
| `fit` | Optional framing with `'full'`, `'medium'` or `'face'`. |
| `locale` | Optional language tag supported by the saved voice. |
| `setId` omitted | Use the saved Set, otherwise the standard background. |
| `setId: 'set_…'` | Use a specific accessible project Set for this session. |
| `setId: null` | Ignore the saved Set and show the standard background. |
| `transparentBackground: true` | Ignore the saved Set and show the host page underneath. Omit the explicit Set ID. |
| `sessionEndpoint` | Same-origin POST endpoint returning a server-authenticated Session Launch. |
| `launch` | An already minted opaque launch for this project, Character and parent origin. Mutually exclusive with `sessionEndpoint`. Configure presentation assets and locale at mint. |

Omit both launch options for browser-only access. A failed server launch never retries in the browser. The browser sends the actual Origin header. Only authenticated mint accepts `integrationOrigin`. Both routes return `{ session, launch }` with `session.target` equal to `'character'`, project and Character IDs, and no Experience or revision ID. Treat the launch as a credential. Never log it, put it in a URL or parse it.

## Playback and lifecycle

- `on('started', handler)` returns an unsubscribe function. The player can require a user gesture. Attaching again to the same element reuses the mount. Create a new handle to switch projects.
- `await speaker.speak(text)` uses the saved voice and project speech pipeline. No microphone or managed agent runs.
- `await speaker.play({ data, encoding: 'audio/wav' })` accepts encoded bytes or a Blob. Raw PCM uses `{ data, format: { encoding: 'pcm_s16le', sampleRate: 24000, channels: 1 } }`. Use `await speaker.play(track)` for an audio MediaStreamTrack.
- `await speaker.interrupt()` stops speech. Use `await speaker.end()` to dispose of the mount and wait for the API to confirm closure. For synchronous unmount hooks, `speaker.destroy()` releases local resources immediately and requests closure in the background. Both use the signed launch from the original website, including for server-authenticated sessions. Keep the page open until `end()` resolves when confirmation matters.

## Usage and troubleshooting

The selected project funds playback under existing credit rules. Text can incur synthesis and animation usage. Supplied audio can incur animation usage without synthesis. Idle mounts do not request speech. Studio previews use the preview billing path. New launches pick up shared Character edits. Set overrides never edit the saved Character.

Check website access, Developer Features, project membership of the Character and Set, and key grants for access errors. For a voice error, try supplied audio or select a compatible saved voice in Studio. A missing container must be mounted in the DOM first. For an expired launch, request a fresh session. Never use an Experience launch or mix target IDs.
