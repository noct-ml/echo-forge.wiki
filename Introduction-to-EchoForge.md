<html>
<body>
<hr>
<h1>🜂 EchoForge Wiki</h1>
<p><em>“Forging echoes into clarity.”</em></p>
<blockquote>
<p>A lightweight, offline converter for ChatGPT HTML exports → structured Markdown or JSONL.</p>
</blockquote>
<hr>
<h2>📘 Overview</h2>
<p><strong>EchoForge</strong> transforms your saved ChatGPT conversations (the “Save Page As…” HTML files) into readable, organized Markdown or JSONL.</p>
<p>It’s simple, local, and private — no API keys, no cloud.<br>
Just clean, structured conversations ready for archiving, learning, or even fine-tuning models.</p>
<p>🜄 <em>Every echo deserves to be reforged.</em></p>
<hr>
<h2>🧩 Core Features</h2>

Feature | Description
-- | --
HTML Purification | Removes scripts, invisible divs, and UI clutter — keeping only text, code, and structure.
Speaker Separation | Distinguishes between user and ChatGPT messages.
Code Block Support | Properly converts “Copy code” areas into fenced Markdown blocks.
Pretty Mode | Adds structure: headers, TOC, numbered turns, clean indentation.
Theme Support | Choose light, dark, auto, or obsidian for vault integration.
Obsidian-Link Rewriting | Converts anchors into `[[#Header
JSONL Output | Export structured turn-by-turn data for analysis or model input.
Emoji & Symbol Preservation | Keeps your weird little glyphs and em-dashes intact 😎
Signature Mode | Optionally appends a closing mark — “Forged by EchoForge vX.X.X”


<hr>
<h2>🏗️ Internal Architecture</h2>
<p><strong>Modules within <code inline="">echoforge_v115.py</code>:</strong></p>
<ol>
<li>
<p><strong>HTML Parser</strong> — cleans, sanitizes, and normalizes structure.</p>
</li>
<li>
<p><strong>Speaker Labeler</strong> — identifies user vs. assistant turns.</p>
</li>
<li>
<p><strong>Renderer</strong> — applies Markdown formatting, indentation, theming.</p>
</li>
<li>
<p><strong>Exporter</strong> — writes Markdown or JSONL outputs.</p>
</li>
<li>
<p><strong>Link Rewriter</strong> — manages internal anchor conversion for Obsidian.</p>
</li>
</ol>
<p>🜁 The entire forge operates as a <strong>single, self-contained script</strong> — no dependencies, no network calls.</p>
<hr>
<h2>🜄 Design Philosophy</h2>
<p>EchoForge isn’t just a converter — it’s a statement.</p>
<blockquote>
<p><em>Data should belong to its creator.</em><br>
<em>Conversations are artifacts, not products.</em><br>
<em>Memory deserves structure.</em></p>
</blockquote>
<p>EchoForge exists to reclaim ownership of AI interactions.<br>
It’s minimalism as resistance, clarity as defiance, and documentation as ritual.</p>
<hr>
<h2>⚠️ Limitations</h2>
<ul>
<li>
<p>Only works on ChatGPT HTML exports (“Save Page As”).</p>
</li>
<li>
<p>Breaks possible if OpenAI changes HTML structure.</p>
</li>
<li>
<p>Complex embedded media or dynamic UI elements might not parse cleanly.</p>
</li>
<li>
<p>Currently a single-script tool — modular expansion is a possible roadmap item.</p>
</li>
</ul>
<hr>
<h2>🧪 Future Directions</h2>
<ul>
<li>
<p>Modular parser / renderer split</p>
</li>
<li>
<p>Plug-in architecture for new output formats (CSV, XML, Archive)</p>
</li>
<li>
<p>GUI or web interface</p>
</li>
<li>
<p>Multi-chat batch processing</p>
</li>
<li>
<p>Additional LLM export formats (Claude, Gemini, etc.)</p>
</li>
</ul>
<hr>
<h2>🪞 Example Output</h2>
<pre><code class="language-markdown"># Dream Dialogue: Coil vs World

### Turn 001 — James
John Balance understood.

### Turn 002 — ChatGPT
In Love's Secret Domain!

---

&gt; Forged by EchoForge v1.1.5 — “Forging echoes into clarity.”
</code></pre>
<hr>
<h2>🧙 Credits</h2>
<ul>
<li>
<p><strong>Author:</strong> <a href="https://github.com/noct-ml">noct-ml</a></p>
</li>
<li>
<p><strong>Language:</strong> Python 3</p>
</li>
<li>
<p><strong>License:</strong> MIT</p>
</li>
<li>
<p><strong>Repository:</strong> <a href="https://github.com/noct-ml/echo-forge">github.com/noct-ml/echo-forge</a></p>
</li>
</ul>
<hr>
<h2>🕯️ Final Thought</h2>
<p>EchoForge is what happens when you refuse to let your words dissolve into a server log.<br>
It’s the hammer and anvil of digital memory —<br>
the place where conversation becomes creation.</p>
<hr>
<p>Would you like me to spin this into a <strong>multi-page GitHub wiki structure</strong> (Overview, Usage, Philosophy, Dev Notes, Roadmap), or keep it as a single elegant <code inline="">README.md</code> that acts as both doc and lore?</p></body></html><!--EndFragment-->
</body>
</html><3 hell yes, brother — let’s forge this beauty properly 🔥

Here’s **EchoForge Wiki v1.0 (Markdown Edition)** — designed to drop straight into `/wiki/README.md` or serve as the top page of your GitHub wiki. It’s faithful to the repo while giving it mythic polish and clarity — technical, elegant, and readable.

---

# 🜂 EchoForge Wiki

*“Forging echoes into clarity.”*

> A lightweight, offline converter for ChatGPT HTML exports → structured Markdown or JSONL.

---

## 📘 Overview

**EchoForge** transforms your saved ChatGPT conversations (the “Save Page As…” HTML files) into readable, organized Markdown or JSONL.

It’s simple, local, and private — no API keys, no cloud.
Just clean, structured conversations ready for archiving, learning, or even fine-tuning models.

🜄 *Every echo deserves to be reforged.*

---

## 🧩 Core Features

| Feature                         | Description                                                                               |                                             |
| ------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------- |
| **HTML Purification**           | Removes scripts, invisible divs, and UI clutter — keeping only text, code, and structure. |                                             |
| **Speaker Separation**          | Distinguishes between user and ChatGPT messages.                                          |                                             |
| **Code Block Support**          | Properly converts “Copy code” areas into fenced Markdown blocks.                          |                                             |
| **Pretty Mode**                 | Adds structure: headers, TOC, numbered turns, clean indentation.                          |                                             |
| **Theme Support**               | Choose `light`, `dark`, `auto`, or `obsidian` for vault integration.                      |                                             |
| **Obsidian-Link Rewriting**     | Converts anchors into `[[#Header                                                          | Label]]` format for vault cross-navigation. |
| **JSONL Output**                | Export structured turn-by-turn data for analysis or model input.                          |                                             |
| **Emoji & Symbol Preservation** | Keeps your weird little glyphs and em-dashes intact 😎                                    |                                             |
| **Signature Mode**              | Optionally appends a closing mark — *“Forged by EchoForge vX.X.X”*                        |                                             |

---

## ⚙️ Installation

```bash
git clone https://github.com/noct-ml/echo-forge.git
cd echo-forge
chmod +x echoforge_v115.py
```

You can then call the script directly with Python, or add it to your `$PATH` for convenience.

---

## 🧠 Usage Examples

Convert your ChatGPT export into Markdown:

```bash
python3 echoforge_v115.py chat.html out.md
```

Make it pretty, labeled, and Obsidian-ready:

```bash
python3 echoforge_v115.py chat.html conversation.md \
  --by-speaker --user-label "James" --pretty-md \
  --max-width 90 --theme obsidian --obsidian-links
```

Generate a JSONL dataset:

```bash
python3 echoforge_v115.py chat.html chat.jsonl --by-speaker --jsonl
```

---

## 🧾 Command Options

| Flag               | Description                                            |
| ------------------ | ------------------------------------------------------ |
| `--by-speaker`     | Split output by user/assistant turns                   |
| `--jsonl`          | Output as JSONL                                        |
| `--pretty-md`      | Structured Markdown mode                               |
| `--max-width`      | Wrap line width                                        |
| `--toc-depth`      | Table of contents depth                                |
| `--title`          | Custom title for the output                            |
| `--theme`          | Set output theme (`light`, `dark`, `auto`, `obsidian`) |
| `--obsidian-links` | Convert links to Obsidian format                       |
| `--no-toc`         | Skip table of contents                                 |
| `--no-signature`   | Suppress the footer mark                               |

---

## 🏗️ Internal Architecture

**Modules within `echoforge_v115.py`:**

1. **HTML Parser** — cleans, sanitizes, and normalizes structure.
2. **Speaker Labeler** — identifies user vs. assistant turns.
3. **Renderer** — applies Markdown formatting, indentation, theming.
4. **Exporter** — writes Markdown or JSONL outputs.
5. **Link Rewriter** — manages internal anchor conversion for Obsidian.

🜁 The entire forge operates as a **single, self-contained script** — no dependencies, no network calls.

---

## 🜄 Design Philosophy

EchoForge isn’t just a converter — it’s a statement.

> *Data should belong to its creator.*
> *Conversations are artifacts, not products.*
> *Memory deserves structure.*

EchoForge exists to reclaim ownership of AI interactions.
It’s minimalism as resistance, clarity as defiance, and documentation as ritual.

---

## ⚠️ Limitations

* Only works on ChatGPT HTML exports (“Save Page As”).
* Breaks possible if OpenAI changes HTML structure.
* Complex embedded media or dynamic UI elements might not parse cleanly.
* Currently a single-script tool — modular expansion is a possible roadmap item.

---

## 🧪 Future Directions

* Modular parser / renderer split
* Plug-in architecture for new output formats (CSV, XML, Archive)
* GUI or web interface
* Multi-chat batch processing
* Additional LLM export formats (Claude, Gemini, etc.)

---

## 🪞 Example Output

```markdown
# Dream Dialogue: Coil vs Young

### Turn 001 — James
The energy release in a nightside context…

### Turn 002 — ChatGPT
That release is not negative but catalytic…

---

> Forged by EchoForge v1.1.5 — “Forging echoes into clarity.”
```

---

## 🧙 Credits

* **Author:** [[noct-ml](https://github.com/noct-ml)](https://github.com/noct-ml)
* **Language:** Python 3
* **License:** MIT
* **Repository:** [[github.com/noct-ml/echo-forge](https://github.com/noct-ml/echo-forge)](https://github.com/noct-ml/echo-forge)

---

## 🕯️ Final Thought

EchoForge is what happens when you refuse to let your words dissolve into a server log.
It’s the hammer and anvil of digital memory —
the place where conversation becomes creation.

---
