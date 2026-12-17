# FiiO KB1K Configurator

Remap the three keys and the knob of a FiiO KB1 / KB1K keypad in your browser. An unofficial alternative to the SayoDevice web app.

**[Open the configurator](https://paulboony.github.io/fiio-kb1k-config/)** · [Try the demo](https://paulboony.github.io/fiio-kb1k-config/?demo) (simulated keypad, no device needed)

## Why use this

- **Tap and long press, mixed.** Tap for play/pause, hold for a layer or a shortcut (for example Mission Control). The official app can only pair key with key or media with media. This page installs a small keypad script that makes the mix possible.
- **Made for this keypad.** Controls are named as you see them (left, middle and right key, knob press and turn), with a tab per layer.
- **Careful with your keypad.** Every write is read back to confirm it. Nothing is permanent until you press Save. Backups take one click. Scripts you made yourself are never overwritten.
- **Private and self-contained.** One HTML file: no dependencies, no account, no network requests.

## Requirements

- Chrome or Edge on a desktop computer (the page uses [WebHID](https://developer.mozilla.org/docs/Web/API/WebHID_API)).
- **macOS:** allow the browser in System Settings → Privacy & Security → Input Monitoring.
- **Linux:** the browser needs read/write access to the keypad's hidraw device, for example with a udev rule for USB vendor `8089`, product `0008`.

Tested on firmware **1.4.3** and **1.2.26**. On other firmware, key changes should work, but the tap / long press script is not offered.

## Usage

1. Plug in the keypad and open the configurator.
2. Click **Connect** and choose **FiiO KB1** in the device picker.
3. Click **Download backup** before changing anything.
4. Pick an action for each control and layer, then click **Write to keypad**. The change works right away, but unplugging the keypad undoes it.
5. When you are happy with it, click **Save permanently**.

To undo everything, click **Load backup**, choose your backup file, then Write and Save.

## Run locally

There is no build step. WebHID only works on `https://` or `localhost`, so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 8766
```

Then open <http://localhost:8766/>. Add `?demo` to use the simulated keypad.

## Files

| File | Purpose |
|---|---|
| `index.html` | The configurator. |
| `kb1k-probe.html` | A read-only probe that reports what a keypad stores, without changing anything. Useful when reporting a problem with untested firmware. |

## Reporting problems

Open an issue with your firmware version (shown after connecting) and what you expected to happen. If the configurator will not connect or shows the wrong controls, run `kb1k-probe.html` and attach its report.

## Credits

The keypad protocol is based on Sayobot's MIT-licensed [Sayo_CLI](https://github.com/Sayobot/Sayo_CLI) and the [SayoDevice manual](https://manual.sayodevice.com/).

## License

[MIT](LICENSE). Not affiliated with FiiO or SayoDevice. Use at your own risk: keep a backup before writing to your keypad.
