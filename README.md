# TokenPace

A standalone, zero-dependency web app for visualizing **LLM streaming token generation speed** (`tok/s`). Use it to get an intuitive feel for how fast a model feels at any reported speed independent of the actual model, API, or hardware.

## Features

- **Wide Speed Range (1–1,000 tok/s):** Adjust throughput with a logarithmic slider, numeric input, or quick presets (`5`, `15`, `45`, `120`, `300` tok/s).
- **TTFT & Jitter Simulation:** Configure **Time to First Token** prefill delay (`0–15,000 ms`) and timing variance (`0–60%`) to simulate real-world responsiveness.
- **Side-by-Side Comparison (A vs B):** Compare two speeds and TTFT delays simultaneously with a finish-time delta readout.
- **Token Boundary Highlighting:** Toggle subword chunk highlighting (~4 characters per token) across built-in samples (**Prose**, **Code**, **JSON**) or your own **Custom Text**.
- **Reading Pace Gauge:** Reference marker comparing live generation speed against typical silent reading pace (~5 tok/s, ~225 words/min).
- **Shareable Config URLs:** Copy a direct link containing your exact settings via query parameters.
- **Light & Dark Themes:** Automatically respects system preference and persists your choice locally.
- **Zero External Dependencies:** Pure HTML, CSS, and vanilla JavaScript in a single `index.html` file. Works offline and requires no build step.

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Start / Pause / Resume stream |
| `R` | Reset simulation |

*(Shortcuts are ignored while typing inside inputs, textareas, or dropdowns.)*

## Shareable URL Parameters

You can pre-configure the visualizer using query parameters:

| Parameter | Description | Range / Values |
| :--- | :--- | :--- |
| `speed` | Channel A speed (`tok/s`) | `1`–`1000` |
| `ttft` | Channel A TTFT (`ms`) | `0`–`15000` |
| `jitter` | Timing jitter (`%`) | `0`–`60` |
| `sample` | Built-in output sample | `prose`, `code`, `json` |
| `tokens` | Highlight token boundaries | `1` |
| `compare` | Enable side-by-side comparison | `1` |
| `speedB` | Channel B speed (`tok/s`) | `1`–`1000` |
| `ttftB` | Channel B TTFT (`ms`) | `0`–`15000` |

**Example:**
```text
?speed=45&ttft=300&compare=1&speedB=120&ttftB=150&tokens=1
```

## Run Locally

No server or installation required—just open `index.html` directly in any modern browser.

## Notes on Accuracy

- Tokenization uses a lightweight client-side subword approximation (~4 characters per token) rather than a model-specific tokenizer (e.g., tiktoken or SentencePiece).
- Timing is driven by `requestAnimationFrame` and `performance.now()` in the browser.

## License

MIT License — see [`LICENSE`](LICENSE) for details.