Before creating an issue, try these troubleshooting steps:

### Connection issues
1. [Try these troubleshooting steps from Apple](https://support.apple.com/en-us/HT201398)
2. Make sure the watch and server are on the same network. Also try disconnecting the watch from the phone and connecting it to your network directly.
3. [Open the inbound port in the Windows Firewall](https://www.howtogeek.com/394735/how-do-i-open-a-port-on-windows-firewall/)

### App issues
1. If you run into issues installing the app on the watch, try installing from the App Store on the watch itself.
2. If you have issues installing the app on a beta version of watchOS, chances are I cannot help you.

### Server issues
1. Make sure to not move the server app files around within the folder, this will break things. You can make shortcuts to the start script, but do not move the start script itself. It will not work.
2. If you are running the app in the Program Files folder, try moving the files somewhere else. There might be a permissions issue.
3. Make sure you have the [prerequisites](https://github.com/Rexios80/Health-Data-Server-Overlay#prerequisites) properly installed.
4. Try running the setup script again.
5. If nothing else works, [open a Command Prompt in the server app folder](https://www.howtogeek.com/howto/windows-vista/stupid-geek-tricks-open-a-command-prompt-from-the-desktop-right-click-menu/) and run the setup and start scripts from there to see any errors they output. If you are not on Windows, do the equivalent for your operating system.

Still have a problem? [Create an issue](https://github.com/Rexios80/Health-Data-Server-Overlay/issues/new?assignees=&labels=&template=bug-report.md&title=)