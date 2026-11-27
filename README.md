# Anonymous Username Generator

A lightweight, privacy-focused username generator that runs entirely in your browser. Generate account names without relying on your real name, birthday, or existing usernames.

## Features

- Four generation modes: two English words with digits, random letters and digits, random letters only, and two English words without digits.
- Configurable username length or numeric suffix length, depending on the selected mode.
- Generate 5, 10, or 20 unique results per batch.
- Optional `@gmail.com` and `@outlook.com` suffixes.
- Individual and bulk clipboard copying.
- Responsive interface with automatic light and dark themes.
- No backend, external dependencies, analytics, or persistent storage.

## Usage

Download [`index.html`](index.html) and open it in a modern browser. No installation or build step is required. The current interface is in Simplified Chinese.

Select a generation mode, adjust the available options, and copy the desired result. If the browser blocks clipboard access, select and copy the text manually.

## Implementation

The entire application is contained in a single HTML file using HTML, CSS, and vanilla JavaScript. Random selections use the Web Crypto API (`crypto.getRandomValues()`) with rejection sampling to avoid modulo bias. A JavaScript `Set` prevents duplicate results within a batch.

## Privacy and limitations

All username generation takes place locally in the browser. The application does not send generated usernames to a server or save generation history. Generated names are not checked for availability and do not guarantee anonymity or prevent account correlation through other identifiers. They are intended as usernames, not passwords.

## License

Released under the [MIT License](LICENSE).
