Before creating an issue, try these troubleshooting steps:

### Connection issues
1. Make sure the server and watch app are both on the latest version. Please read the release notes for new versions.
2. [Try these troubleshooting steps from Apple](https://support.apple.com/en-us/HT201398)
3. Make sure the watch and server are on the same network. Also try disconnecting the watch from the phone and connecting it to your network directly.
4. [Open the inbound port (default is 3476) in the Windows Firewall](https://www.howtogeek.com/394735/how-do-i-open-a-port-on-windows-firewall/)

### App issues
1. If you run into issues installing the app on the watch, try installing from the App Store on the watch itself.
2. If the app does not seem to be collecting heart rate or calorie data, make sure the app has the correct Health permissions in the watch settings.
### Server issues
1. If you are running the server application in the Program Files folder, try moving the files somewhere else. There might be a permissions issue.
2. If the server application is closing instantly, try running it from the command line to see any errors it is printing out (this should no longer be necessary).

Still have a problem? [Create an issue](https://github.com/Rexios80/Health-Data-Server-Overlay/issues/new?assignees=&labels=&template=bug-report.md&title=)