# Lights Up! 💡⌨️

A lightweight macOS utility that turns on the backlight for external USB keyboards that rely on the **Scroll Lock** LED signal (such as the **Mad Dog GK500**, Cooler Master Devastator, and other budget gaming keyboards).

## Why does this exist?
On Windows and Linux, pressing the `Scroll Lock` key sends a hardware LED signal that toggles the backlight on many budget mechanical and membrane keyboards. 

On **macOS**, Apple maps the Scroll Lock key to decrease screen brightness instead of sending the HID LED state to the keyboard—leaving your keyboard backlight permanently stuck off. **Lights Up!** bypasses this limitation by sending the proper HID LED report directly to your connected USB keyboards.

## Features
* **One-Click Activation:** Just open the file—it launches Terminal automatically and lights up your keyboard.
* **Plug & Play:** No coding, compiling, or complex setup required.
* **Lightweight:** Fast execution with zero background apps.

## Tested Keyboards
* **Mad Dog GK500**
* *Have you tested this with another keyboard (e.g., Cooler Master Devastator, Redragon, etc.)? Open an issue or PR to add it to the list!*

## How to Use

1. Download the latest version from the [Releases](../../releases) page (or download the repository files).
2. Locate the **Lights Up!** file in Finder and **double-click** to open it.
3. Terminal will open automatically and turn on your keyboard's backlight.

> **First-Time Mac Security Note:** Because this tool isn't from the App Store, macOS might block it the first time you double-click it. To allow it:
> 1. **Right-click** (or Control-click) the file and select **Open**, then click **Open** in the pop-up.
> 2. Alternatively, go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway**.
> 3. If prompted, grant **Input Monitoring** permissions so it can communicate with your USB keyboard.

## Contributing
Contributions, bug reports, and pull requests are welcome! If you successfully use **Lights Up!** with another keyboard model, feel free to open an issue or pull request to add it to the Tested Keyboards list.

## License
Distributed under the MIT License. See `LICENSE` for more information.
