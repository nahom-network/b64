# b64

A small, lightweight HTML-based Base64 encoder/decoder demo and utility.

This repository contains a simple HTML page (and supporting assets) that lets you encode and decode text using Base64 directly in the browser. It's perfect as a small utility, demo, or starting point for embedding Base64 functionality in other projects.

## Features

- Encode text to Base64
- Decode Base64 to text
- Pure client-side (no server required)
- Minimal, easy-to-read HTML/CSS/JavaScript source for learning and customization

## Demo / Quick start

1. Clone the repository:

   git clone https://github.com/nahom-network/b64.git

2. Open the demo in your browser:

   - Open `index.html` in your favorite browser (double-click or use `file://` URL).
   - If you prefer, serve the folder using a local static server (for example: `npx http-server` or `python -m http.server`) and visit `http://localhost:8080`.

3. Use the page to paste text and click the provided buttons to encode or decode.

## Usage

- Paste any text into the input field and click "Encode" to get the Base64 representation.
- Paste a Base64 string and click "Decode" to get the original text back.

Notes:
- This demo operates entirely in the browser; no data is sent to any server.
- For binary data or file uploads, extend the demo to handle ArrayBuffers / FileReader APIs.

## Development

- Edit `index.html`, any CSS files, or JavaScript files in the repo.
- Keep changes small and focused; this repo is intended to be minimal and easy to follow.

Suggested dev workflow:

1. Create a branch for your change: `git checkout -b feature/my-change`
2. Make edits and test locally in the browser.
3. Commit and push, then open a pull request.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with a clear description of the change.

- Bug reports and feature requests: open an issue
- Small fixes and improvements: open a pull request against `main`

Please follow standard open-source contribution etiquette and include tests or manual reproduction steps where applicable.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contact

Created and maintained by nahom-network.
