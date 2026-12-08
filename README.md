# Lights Up! 💡⌨️

A lightweight macOS utility that turns on the backlight for external USB keyboards that rely on the **Scroll Lock** LED signal (such as the **Mad Dog GK500**, Cooler Master Devastator, and other budget gaming keyboards).

## Why does this exist?
On Windows and Linux, pressing the `Scroll Lock` key sends a hardware LED signal that toggles the backlight on many budget mechanical and membrane keyboards. 

On **macOS**, Apple maps the Scroll Lock key to decrease screen brightness instead of sending the HID LED state to the keyboard—leaving your keyboard backlight permanently stuck off. **Lights Up!** bypasses this limitation by sending the proper HID LED report directly to your connected USB keyboards.

## Features
* **Instant Backlight Toggle:** Forces the Scroll Lock LED signal on macOS so your keyboard lights up immediately.
* **Plug & Play:** Works with external USB keyboards without needing complex kernel extensions.
* **Lightweight:** Runs quietly with minimal system resource usage.

## Tested Keyboards
* **Mad Dog GK500**
* *Have you tested this with another keyboard (e.g., Cooler Master Devastator, Redragon, etc.)? Open an issue or PR to add it to the list!*

## Installation & Usage

### Option 1: Download Pre-built Release (Recommended)
1. Go to the [Releases](../../releases) page.
2. Download the latest version of **Lights Up!**.
3. Move the app to your `Applications` folder (or run the binary from your Terminal).
4. *Note: Because this app is unsigned, macOS Gatekeeper may block it on first launch. Right-click (or Control-click) the app and select **Open**, or go to **System Settings > Privacy & Security** and click **Open Anyway**.*

### Option 2: Build from Source
```bash
# Clone the repository
git clone https://github.com
cd YOUR-REPO-NAME

# Add your build/run instructions here (e.g., swift build, make, gcc, etc.)
```

## Permissions
Depending on your macOS version, you may need to grant **Input Monitoring** permissions (**System Settings > Privacy & Security > Input Monitoring**) so the app can communicate with your USB keyboard's HID interface.

## Contributing
Contributions, bug reports, and pull requests are welcome! If you successfully use **Lights Up!** with another keyboard model, feel free to submit a pull request to update the Tested Keyboards list.

## License
Distributed under the MIT License. See `LICENSE` for more information.

