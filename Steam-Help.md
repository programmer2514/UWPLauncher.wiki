# Adding a UWP App/Game to Steam

There are several methods available for adding a UWP application to Steam.
This page will walk you through each one:

_NOTE: If you would like to extract the icon from an application to use in one of these, see [Extracting Application Icons](https://github.com/calclover2514/UWPLauncher/wiki/Extracting-Application-Icons)_

## Method #1: Use the automated `Add to Steam` menu

1. _Coming Soon :P_

## Method #2: Use `Create Shortcut` to add the app

## Method #3: Use `Command Copy` to add the app

| Pros                                                       | Cons                                                               |
|------------------------------------------------------------|--------------------------------------------------------------------|
| • Does not require UWPLauncher to exist in order to launch | • Cannot launch an app fullscreen<br>• Does not create an app icon |

1. Double-click on UWPLauncher.exe or run `UWPLauncher.exe --gui` from the command line

2. Select the application you would like to add to Steam in the apps list (See _[GUI Features](https://github.com/calclover2514/UWPLauncher/wiki/GUI-Features)_ for more information)

3. Click <kbd>Copy Launch Command to Clipboard</kbd> or press <kbd>Ctrl + C</kbd>

4. Launch Steam

5. Click `Add a Game` in the bottom left corner and choose `Add a Non-Steam Game`

6. Select `Browse...`

7. Navigate to `C:\Windows\` and select `explorer.exe`

8. Right click `explorer` in the left pane and select `Properties...`

9. In the box that says `explorer`, replace that with the name of your app (e.g. `Calculator`)

10. In the target box, delete everything and paste in the launch command you copied in step #3

11. If you wish, you can also select a custom icon by clicking `Choose Icon...`

12. Select `Close` and you are done!

## Method #4: Use custom commands to add the app