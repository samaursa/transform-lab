# Inside a Language Model — Transformer Lab

An interactive, animated exploration of modern AI, transformer architectures, and neural network reasoning.

**Live site:** https://samaursa.github.io/transform-lab/

## Overview

Transformer Lab is a single-page teaching tool that follows one prompt through the inference pipeline of a decoder-only transformer: from text, to tokens, to vectors, through attention and a feed-forward network, to a probability distribution over the next token, and back around the autoregressive loop.

Its purpose is to make the mechanism concrete. Every matrix and probability bar shown in the numerical stages is computed live in the browser by a small transformer block, so the reader sees real tensors changing rather than a static diagram. It also addresses a common misconception directly: a next-token training objective trains the whole computation graph, and does not limit a model to word-frequency statistics.

## Key features

- **Nine-stage walkthrough:** tokenization, embeddings, normalization and Q/K/V projections, causal self-attention, residual connections and MLP, unembedding and softmax, the autoregressive loop, learned reasoning, and training.
- **Two explanation modes:** ELI5 (default) and Technical, switchable at any time without losing your place.
- **Two prompt examples:** arithmetic (`2 + 3 =`) and pronoun reference (`Alice gave Bob her book.`).
- **Live numerical simulation:** embeddings, RMS normalization, rotary position encoding (RoPE), Q/K/V projections, causal attention, residual updates, a gated feed-forward network, logits and softmax, all computed in JavaScript and rendered as colour-coded matrices and probability bars.
- **Token generation:** generate the highest-probability token or sample from the distribution, and watch every stage recompute on the extended context (up to 12 generated tokens).
- **Per-token inspection:** choose which token's query, key, value and attention weights to examine.
- **Animated playback:** Play/Pause with Normal, Fast and Slow speeds, plus Previous/Next buttons, a clickable contents list, and Reset.
- **Appearance:** Dark (default), Light and System themes; the choice is remembered in `localStorage`.
- **Responsive and accessible:** desktop and mobile layouts, keyboard-focus styles, and reduced-motion support.
- **Self-contained:** one HTML file. No frameworks, build step, external requests, API keys or backend.

## ELI5 and Technical modes

Both modes cover the same nine stages and use the same underlying calculations.

| | ELI5 (default) | Technical |
|---|---|---|
| Audience | Readers new to the subject | Readers comfortable with linear algebra and ML terminology |
| Text | Plain-language description of each step, with a "Why this matters" note. Real terms (token, embedding, attention, softmax) are kept and defined. | Concise technical description with the governing formulas |
| Visuals | A reduced view focused on one selected token | Full tensors: all token rows for X, N, Q, K, V, masked scores, attention weights, residual stream and MLP features |

Use the **ELI5 / Technical** switch at the top of the page to change mode.

## Running locally

No installation is required.

**Option 1 — open the file.** Double-click `index.html`, or open it from your browser's File menu.

**Option 2 — serve it over HTTP** (closest to how GitHub Pages serves it):

```sh
python -m http.server 8000
```

Then browse to http://localhost:8000/.

## Updating and deploying

The site is served by GitHub Pages directly from the root of the `main` branch. There is no build step: whatever `index.html` is on `main` is what is published.

1. Edit `index.html` (and `README.md` if behaviour or content changed).
2. Check the page locally in a browser.
3. Commit and push:

   ```sh
   git add index.html README.md
   git commit -m "Describe the change"
   git push origin main
   ```

4. GitHub Pages rebuilds automatically, usually within a minute or two. Progress is visible under the repository's **Actions** tab ("pages build and deployment"), or with `gh run list`.
5. Reload the live site. A hard refresh may be needed to bypass the browser cache.

Keep the page self-contained: all paths must stay relative or inline, since the site is served from the `/transform-lab/` sub-path rather than the domain root.

## Technical limitations

**This is a synthetic simulation, not a trained language model.**

- **Synthetic weights.** All weight matrices are filled by a deterministic pseudo-random generator. They contain no learned arithmetic or linguistic knowledge, so the predicted tokens are numerically real but semantically meaningless. The toy model does not know that 2 + 3 = 5.
- **Toy scale.** One attention head, one transformer block, a hidden dimension of 8, an MLP width of 12 and a fixed 20-token teaching vocabulary. Production models use learned subword tokenizers, thousands of dimensions, many heads and many stacked layers, and may add techniques such as grouped-query attention or mixture-of-experts. Exact implementations vary between models.
- **Scripted reasoning demonstration.** The "example continuation" in stage 8 is written in advance. It illustrates what a trained model might produce; it is not a trace of this simulation or of any real model.
- **No training.** The training stage is explanatory only. No loss is computed and no weights are updated.
- **No caching.** The lab recomputes the whole context for every generated token for clarity. Production inference normally caches earlier keys and values.
- **Interpretability caveat.** Attention weights show how information is routed. They are not a reliable explanation of a model's decision, and the individual coordinates of these synthetic vectors carry no assigned meaning.
- **Browser requirements.** A current browser with JavaScript enabled. If `localStorage` is unavailable, the page still works but the theme choice is not remembered.

## Acknowledgements and references

The page is an independent teaching simulation. Its presentation draws on the following works, which are also linked from the page as further reading:

- [Distill — How to Use t-SNE Effectively](https://distill.pub/2016/misread-tsne/)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — Jay Alammar
- [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) — Polo Club of Data Science
