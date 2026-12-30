# Flynt for Sublime Text

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Sublime Text](https://www.sublimetext.com).


![Flynt dark and light](assets/screenshot.png)
## Install

### Manual

Copy the color scheme files into your Sublime Text `Packages/User/` directory:

**macOS:**
```sh
cp themes/flynt-dark.sublime-color-scheme ~/Library/Application\ Support/Sublime\ Text/Packages/User/
cp themes/flynt-light.sublime-color-scheme ~/Library/Application\ Support/Sublime\ Text/Packages/User/
```

**Linux:**
```sh
cp themes/flynt-dark.sublime-color-scheme ~/.config/sublime-text/Packages/User/
cp themes/flynt-light.sublime-color-scheme ~/.config/sublime-text/Packages/User/
```

**Windows (PowerShell):**
```powershell
Copy-Item themes\flynt-dark.sublime-color-scheme "$env:APPDATA\Sublime Text\Packages\User\"
Copy-Item themes\flynt-light.sublime-color-scheme "$env:APPDATA\Sublime Text\Packages\User\"
```

### Package Control

Not yet listed on Package Control. Once published, open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), run **Package Control: Install Package**, and search for **Flynt**.

## Activate

1. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Select **UI: Select Color Scheme**
3. Choose **Flynt Dark** or **Flynt Light**

To follow your OS light/dark appearance automatically, add this to your Preferences (`Preferences: Settings`):

```json
{
    "color_scheme": "auto",
    "dark_color_scheme": "flynt-dark.sublime-color-scheme",
    "light_color_scheme": "flynt-light.sublime-color-scheme"
}
```

## Building from source

Color schemes are generated from [`theme.sublime-color-scheme.tmpl`](theme.sublime-color-scheme.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.sublime-color-scheme.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
