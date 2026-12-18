# ScanX

A lightweight, browser-based QR code generator for plain text and URLs, built with HTML, CSS, and vanilla JavaScript.

[Live demo](https://phinix-morgan.github.io/ScanX/) · [Report an issue](https://github.com/Phinix-Morgan/ScanX/issues)

## Features

- Generate QR codes from non-empty text or URLs.
- Display the generated QR code directly in the browser.
- Show a loading state while requesting the QR image.
- Avoid duplicate consecutive requests and hide the result when the input is cleared.
- Responsive interface with a dedicated About page.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application and About page |
| CSS3 | Layout, styling and transitions |
| JavaScript | Input handling, request construction and UI state |
| [QR Server API](https://goqr.me/api/) | Remote QR image generation |
| Font Awesome 6.6.0 / Google Fonts | Icons and typography (CDN-hosted) |

## Getting started

### Prerequisites

- A modern web browser with JavaScript enabled.
- Internet access to the QR Server API for generation, and to the font/icon CDNs for the intended appearance.
- Git, if cloning the repository. Alternatively, download and extract the ZIP from GitHub.
- Python 3, only if using the optional local HTTP server below.

No Node.js, npm installation, API key, environment variables, database, or application backend is required.

### 1. Get the source

```bash
git clone https://github.com/Phinix-Morgan/ScanX.git
cd ScanX
```

### 2. Run locally

**Option A — open directly**

Open `index.html` in your browser. On Linux, you can run `xdg-open index.html` from the repository root.

**Option B — serve over HTTP**

From the repository root, run:

```bash
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000` if Python is installed via the Python launcher.

Visit [http://localhost:8000](http://localhost:8000). Press `Ctrl+C` in the terminal to stop the server.

## Usage

1. Enter plain text or a URL in the input field (for example, `https://example.com`).
2. Select **Generate QR Code**.
3. Wait for the QR image to appear.
4. Scan the image with a compatible QR scanner and verify the decoded content.
5. To generate another code, change the input and select the button again. Clear the input to hide the current result.

## How it works

```mermaid
flowchart LR
    A[Text or URL] --> B[Trim input and reject empty or repeated values]
    B --> C[Request QR image from QR Server API]
    C --> D[Browser loads QR image]
    D --> E[Reveal generated code]
```

The client requests a 200 × 200 QR image from `https://api.qrserver.com/v1/create-qr-code/` using the `size` and `data` query parameters. The browser displays the image after its load event. There is no project-specific backend.

> [!IMPORTANT]
> Entered content is sent to a third-party service in the request URL. Do not submit passwords, private tokens, or other sensitive information. QR codes encode data; they do not encrypt it.

## Project structure

```text
ScanX/
├── index.html    # Main generator interface
├── index.js      # Input handling and QR image requests
├── styles.css    # Generator page styling
├── about.html    # Project information
├── style.css     # About page styling
└── README.md
```

## Deployment

ScanX is a static site. Publish the repository root with `index.html` as the entry point on any static hosting service. For GitHub Pages, select the branch containing the site and the root (`/`) folder as its publishing source under **Settings → Pages**.

Keep the HTML, JavaScript and CSS files together so their relative references resolve correctly.

## Troubleshooting and limitations

| Issue | What to check |
| --- | --- |
| QR code does not appear | Confirm the input is non-empty, the browser has internet access, and requests to the QR service are not blocked. |
| Button remains in the loading state | The current version has no explicit image-error handler. Reload the page and retry. |
| QR code contains unexpected text | Input is currently interpolated into a query string without URL encoding. Characters such as `&` and `#` can affect the result; verify the decoded content. |
| Icons or preferred font are missing | Check connectivity to Font Awesome and Google Fonts. |

The current version does not provide built-in image download, QR scanning, custom colors, or generation history.

## License

The original project documentation identifies the MIT License. A standalone license file has not yet been included in the repository.
