The following is the help text displayed by the application when the switch `/?`, `-h`, or `--help` is passed to it:
```
Executes or creates a link to any Universal Windows Program.

uwplauncher [option] [-p] [-n] [appid]
UWPLAUNCHER [OPTION] [/P] [/N] [APPID]

Options:
  /C, -c, --clean-data         Remove psexec.exe, app lists, and converted .ico files, standalone
  /D, -d, --download-psexec    Download psexec.exe, overwrites current copy, standalone
  /F, -f, --fullscreen         Launch the specified application in fullscreen mode
  /G, -g, --gui                Start the application in GUI mode, standalone
  /?, -h, --help               Shows this help text, standalone
  /I, -i, --get-icon           Extracts the icon of the specified application instead of launching it
  /L, -l, --link               Create a link to the specified application instead of launching it
  /N, -n, --name               Specifies that AppID should be a name, if omitted, uses unique ID
  /P, -p, --png                Outputs a .png instead of a .ico, only used with --get-icon
  /S, -s, --add-to-steam       Adds the specified application to Steam, NOT IMPLEMENTED
  /U, -u, --update-lists       Updates the lists necessary to perform operations, standalone

If the name switch is omitted, AppID should be the unique identifier of the app to launch
  Ex:  uwplauncher Microsoft.WindowsCalculator_8wekyb3d8bbwe!App

If the name switch is specified, AppID should be the literal name of the app to launch
  Ex:  uwplauncher --name Calculator
```

## Examples
- Launch **Bing Weather** fullscreen using the name switch:
  - `uwplauncher -f -n Weather`
- Add **3D Viewer** to the current user's desktop omitting the name switch:
  - `uwplauncher -l Microsoft.Microsoft3DViewer_8wekyb3d8bbwe!Microsoft.Microsoft3DViewer`
- Extract the icon from **Calculator** as a png using the name switch:
  - `uwplauncher -i -p -n Calculator`

&nbsp;

_If you would like more documentation of available commands, please [post an issue](https://github.com/calclover2514/UWPLauncher/issues/new) and I will update this wiki page as soon as possible._