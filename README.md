# DevToolKit

**Free, fast, privacy-first developer tools that run entirely in your browser.**

No tracking. No sign-up. No server calls. Every tool processes data 100% client-side using JavaScript.

🌐 **Live:** Open `index.html` in any modern browser — works offline too.

---

## 🛠️ Tools (10)

### Formatters & Validators
| Tool | File | Description |
|------|------|-------------|
| **JSON Formatter & Validator** | `json-formatter.html` | Beautify, validate, and minify JSON with syntax highlighting and error detection |
| **Markdown Preview** | `markdown-preview.html` | Live side-by-side Markdown editor with instant HTML preview |
| **Regex Tester** | `regex-tester.html` | Test regex patterns with real-time match highlighting and capture group display |

### Encoders & Generators
| Tool | File | Description |
|------|------|-------------|
| **Base64 Encoder/Decoder** | `base64.html` | Encode text to Base64 or decode Base64 back to plain text (UTF-8 support) |
| **URL Encoder/Decoder** | `url-encoder.html` | Encode/decode special characters for URLs |
| **UUID Generator** | `uuid-generator.html` | Generate RFC 4122 v4 UUIDs — single or bulk |
| **Hash Generator** | `hash-generator.html` | Generate MD5, SHA-1, SHA-256, and SHA-512 hashes |
| **Lorem Ipsum Generator** | `lorem-ipsum.html` | Generate placeholder text by paragraphs, sentences, or words |

### Converters & Counters
| Tool | File | Description |
|------|------|-------------|
| **Color Converter** | `color-converter.html` | Convert between HEX, RGB, HSL with live swatch and contrast preview |
| **Word & Character Counter** | `word-counter.html` | Count words, characters, sentences, paragraphs, reading & speaking time |

---

## 🏗️ Tech Stack

- **HTML5** — Semantic, accessible markup
- **CSS3** — Custom properties (CSS variables), dark/light theme, responsive design
- **Vanilla JavaScript** — Zero dependencies, no frameworks, no build tools
- **Shared `styles.css`** — Consistent design system across all tools
- **Web Crypto API** — Used for hash generation (SHA-256, SHA-512, etc.)
- **Clipboard API** — One-click copy functionality

### Design Principles

- **Privacy-first** — All processing happens in the browser. No data ever leaves the device.
- **No dependencies** — Each tool is a single HTML file that links to a shared CSS file. Download and use offline.
- **Free forever** — No premium tier, no limits, no ads.
- **Open source** — All code is readable right in the page source.
- **Mobile responsive** — Every tool works on phones, tablets, and desktops.
- **Dark/Light mode** — System-respecting theme toggle with localStorage persistence.

---

## 📁 Project Structure

```
devtoolkit/
├── index.html              # Homepage — links to all tools
├── styles.css              # Shared design system
├── README.md               # This file
├── json-formatter.html     # JSON Formatter & Validator
├── base64.html             # Base64 Encoder/Decoder
├── url-encoder.html        # URL Encoder/Decoder
├── uuid-generator.html     # UUID Generator
├── hash-generator.html     # Hash Generator
├── lorem-ipsum.html        # Lorem Ipsum Generator
├── color-converter.html    # Color Converter
├── word-counter.html       # Word & Character Counter
├── markdown-preview.html   # Markdown Preview
└── regex-tester.html       # Regex Tester
```

---

## 🚀 Planned Future Tools (20)

1. **JWT Decoder** — Decode and inspect JSON Web Tokens (header, payload, signature)
2. **Timestamp Converter** — Convert between Unix timestamps, ISO 8601, and human-readable dates
3. **Diff Checker** — Compare two blocks of text with highlighted additions/deletions
4. **CSS Minifier / Beautifier** — Minify or format CSS code
5. **HTML Entity Encoder** — Encode/decode HTML entities (`&amp;`, `&lt;`, etc.)
6. **JavaScript Minifier** — Minify JS code for production
7. **QR Code Generator** — Generate QR codes from text or URLs
8. **SVG Optimizer** — Clean and optimize SVG markup
9. **Cron Expression Parser** — Human-readable descriptions of cron schedules
10. **IP Address Lookup** — Display info about your public IP (uses external API)
11. **Password Generator** — Generate strong random passwords with configurable rules
12. **JSON to CSV Converter** — Convert JSON arrays to CSV format and vice versa
13. **SQL Formatter** — Beautify and format SQL queries
14. **YAML ↔ JSON Converter** — Convert between YAML and JSON
15. **HTTP Status Code Reference** — Searchable list of HTTP status codes with descriptions
16. **Chmod Calculator** — Convert between symbolic and numeric Unix file permissions
17. **Image to Base64** — Convert images to Base64 data URIs
18. **Text Case Converter** — camelCase, PascalCase, snake_case, UPPER, lower, Title Case
19. **JSON Path Evaluator** — Query JSON documents with JSONPath expressions
20. **Slug Generator** — Convert titles/text into URL-friendly slugs

---

## 🤝 Contributing

Each tool is a self-contained HTML file. To add a new tool:

1. Create a new `.html` file following the existing pattern
2. Link `styles.css` for consistent styling
3. Include: header, theme toggle, tool UI, "How to Use" section, "About This Tool" section, footer
4. Add a card entry in `index.html`
5. Update this README

---

## 📄 License

Free to use, modify, and distribute. Built with ❤️ for developers everywhere.
