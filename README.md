# Audio player

A single static page that plays an audio file from a URL with speed
controls. It exists because some chat clients' built-in audio players have
no speed setting.

## Usage

The audio URL, and optionally a title, go after `#` as form-encoded fields:

```
https://<host>/audioplayer/#url=https%3A%2F%2Fexample.com%2Ftalk.mp3&title=My%20talk
```

Without a title the page shows the file's name. Keeping everything in the
fragment means neither reaches the server hosting the page. The older form,
the bare URL after `#`, still works.

Controls: play/pause and seek via the browser's native player, skip
buttons for ±10 and ±30 seconds, a speed slider from 0.5× to 3×, preset
speed buttons, and a pitch-preservation toggle. The chosen speed is
remembered in the browser.

Keyboard: space plays and pauses, left and right arrows skip 10 seconds,
`[` and `]` change speed by 0.25, and the digits 0 to 9 jump to that tenth
of the file.

## Hosting

There is no build step and nothing to install. Any static host works. For
GitHub Pages: repository settings, Pages, deploy from the `main` branch,
root directory.

The audio file must be served over HTTPS from a host that supports range
requests, or seeking will not work. No CORS configuration is needed on the
audio host because the page uses only the audio element.

## Development

Open `index.html` in a browser. A local file can be tested with a local
HTTP server such as `python3 -m http.server`, since `file:` pages cannot
load `file:` audio in most browsers.

## License

MIT, see `LICENSE`.
