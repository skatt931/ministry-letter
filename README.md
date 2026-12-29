# Лист з Міністерства Магії

A one-page, candlelit letter reveal in Ukrainian, made in the spirit of the wizarding world.

**Live page:** https://skatt931.github.io/ministry-letter/

## What happens

1. A blank, enchanted envelope drifts down through the dark.
2. Cast «Ревеліо» (type it, or tap the wand) and the green ink writes the address in; a «Абсолютно секретно» stamp lands last.
3. Touch the envelope: it turns over, the wax seal cracks, the flap lifts and the letter is drawn out.
4. The letter unfolds to show its message.

The music and every sound (wings, paper, wax, quill, stamp) are synthesized live in the browser with the Web Audio API; there are no audio files. Fonts come from Google Fonts.

## Editing the text

Everything is in `index.html`:

- Envelope: the `.from`, `.addr`, `.note` and `.stamp` elements near the top of `<body>`.
- Letter: the `<template id="letter">` block.

The letter resizes itself to the text, and the folds are placed between lines automatically.
