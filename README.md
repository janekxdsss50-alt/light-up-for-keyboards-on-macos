# Lights Up! 💡⌨️

A lightweight macOS terminal utility that turns on the backlight for external USB keyboards that rely on the **Scroll Lock** LED signal (such as the **Mad Dog GK500**, Cooler Master Devastator, and other budget gaming keyboards).

## Why does this exist?
On Windows and Linux, pressing the `Scroll Lock` key sends a hardware LED signal that toggles the backlight on many budget mechanical and membrane keyboards. 

On **macOS**, Apple maps the Scroll Lock key to decrease screen brightness instead of sending the HID LED state to the keyboard—leaving your keyboard backlight permanently stuck off. **Lights Up!** bypasses this limitation by sending the proper HID LED report directly to your connected USB keyboards from the Terminal.

## Features
* **Instant Backlight Control:** Forces the Scroll Lock LED signal on macOS so your keyboard lights up immediately.
* **Pure Terminal Tool:** Runs directly in your command line—no GUI, no background daemons, and no extra bloat.
* **Lightweight:** Fast execution with minimal system footprint.

## Tested Keyboards
* **Mad Dog GK500**
* *Have you tested this with another keyboard (e.g., Cooler Master Devastator, Redragon, etc.)? Open an issue or PR to add it to the list!*

## Installation

1. Go to the [Releases](../../releases) page and download the latest `lightsup` file (or clone/download the repository).
2. Open **Terminal** and go to the folder where you downloaded it:
   ```bash
   cd ~/Downloads
   ```
3. Make the file executable:
   ```bash
   chmod +x lightsup
   ```
4. *(Optional)* Move it to `/usr/local/bin/` if you want to run the command from any folder:
   ```bash
   sudo mv lightsup /usr/local/bin/
   ```

## Usage

Run the command in your Terminal:

```bash
./lightsup
```
*(Or simply `lightsup` if you moved it to `/usr/local/bin/`.)*

> **Note:** If macOS blocks the command on your first run, open **System Settings > Privacy & Security** and click **Allow Anyway**, or grant your Terminal app **Input Monitoring** permissions if prompted.

## Contributing
Contributions, bug reports, and pull requests are welcome! If you successfully use **Lights Up!** with another keyboard model, feel free to open an issue or pull request to add it to the Tested Keyboards list.

## License
Distributed under the MIT License. See `LICENSE` for more information.

