---
title: Animate a Character
description: Play host-supplied text or speech through a saved Character.
---

Use `Character.create()` when your app supplies every line of text or audio. The Character supplies the look and saved voice. The project supplies speech settings, permissions and credits. Personality and instructions are ignored. For a character that listens and responds, [create an Experience](/getting-started/quick-start/).

## Prepare your project

1. In Studio, open the project's Character and choose **Publish → Just the character**. A workspace owner can activate Developer Features. The wizard previews the saved look and gives you code without creating a deployment.
2. Register your website, including scheme and port. For browser-only use, enable **Allow public client-only embeds**. Check localhost separately. Inherited website settings apply unless the project customises them.
3. Install `@liforma/client@0.6.0` and copy the IDs from Studio. Give your container a height.

Every eligible Character in the project shares this policy. Visitors on allowed websites can spend project credits. For restricted audiences use server authentication and disable public embeds for the project. Changing these settings can affect Experience embeds too.

## Speak from a browser

Add `<div id="speaker" style="height:480px"></div>` to your page. Run this in a browser module after the element exists.

```js
import { Character } from '@liforma/client';

const speaker = await Character.create({
  projectId: 'YOUR_PROJECT_ID',
  characterId: 'YOUR_CHARACTER_ID'
});
speaker.on('started', async () => {
  try {
    await speaker.speak('Welcome to the demonstration.');
  } catch (error) {
    console.error('Playback failed', error);
  }
});
await speaker.attach({ container: '#speaker', fit: 'medium' });
window.addEventListener('pagehide', () => speaker.destroy(), { once: true });
```

Press Start in the player if prompted. Wait for `started` before playback. In a single-page app, destroy the handle when the view unmounts.

## Use your own speech

Replace the call to `speak` inside the handler with the following code. Supply a recording you have permission to use.

```js
const response = await fetch('/speech.wav');
if (!response.ok) throw new Error('Could not load speech.wav');
await speaker.play({ data: await response.arrayBuffer(), encoding: 'audio/wav' });
```

For streaming, pass a live audio track from your application to `speaker.play(track)`. Your app owns the track and should stop it on teardown. A saved voice is required on every Character, but supplied audio bypasses synthesis. You can still play audio if the voice is incompatible with the selected project.

## Authenticate on your server

Add `sessionEndpoint: '/api/character'` to the options above. The SDK posts the target there. Authorise the signed-in user before minting. Keep the key, approved project, Character and registered site origin on your server. This Express example assumes session middleware supplies `req.user`.

```js
app.post('/api/character', async (req, res) => {
  const { APP_ORIGIN, PROJECT_ID, CHARACTER_ID, LIFORMA_API_KEY } = process.env;
  if (!APP_ORIGIN || !PROJECT_ID || !CHARACTER_ID || !LIFORMA_API_KEY)
    return res.sendStatus(503);
  if (req.get('Origin') !== APP_ORIGIN || !req.user?.canPlayCharacter)
    return res.sendStatus(403);
  const response = await fetch('https://api.liforma.ai/v1/sessions', {
    method: 'POST', redirect: 'error',
    headers: {
      Authorization: 'Bearer ' + LIFORMA_API_KEY,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      projectId: PROJECT_ID, characterId: CHARACTER_ID,
      integrationOrigin: APP_ORIGIN
    })
  });
  res.set('Cache-Control', 'private, no-store');
  res.status(response.status).json(await response.json());
});
```

Choose a key with a grant for the project. Use an exact origin such as `https://training.example.com`. For Set overrides, configure approved values on the server. Never forward arbitrary client options. Server mint works with public embeds off. Switching snippets leaves project permissions unchanged.

If your app supplies an external agent, you control the conversation and its safeguards. Liforma's managed conversation safeguards do not apply to direct playback.

Try [the runnable Character project](https://github.com/LiformaLtd/examples.liforma.ai/tree/main/examples/character) for both authentication modes, streaming and using one Character in two projects. See the [SDK reference](/sdk-reference/character/) for configuration and errors.
