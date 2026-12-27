# Word Alchemy

Words are points in a space of meaning. Add and subtract them like numbers and land on the target word. The classic example is king - man + woman = queen.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Live: https://wordalchemy-mmbm.surge.sh

## How it works
- The game embeds a word list with `POST /v1/embeddings` (`openai/text-embedding-3-small`).
- Your three words are mixed as `A - B + C` and compared with every word by cosine similarity, computed in the browser.
- The target word's rank decides your points. Five rounds per game.
- Sign in with the Pollinations Connect button. No key is pasted or stored.

Single static file, no backend. MIT license.
