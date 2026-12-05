STARFISH - installable phone app
One thing. Five minutes. Better life.

This folder is the whole app. It is a "progressive web app": you put the folder on any
web host once, open the address on your phone, and install it like a normal app. After
that it runs offline from your home screen. Your progress is stored on the phone.

1) Download it
   You found the GitHub so that's a good start.

2) INSTALL IT
   - Android (Chrome): open the address, tap the menu (three dots), then "Install app"
     (or "Add to Home screen"). Starfish also has an "Install Starfish on this phone"
     button in its own menu when Chrome offers it.
   - iPhone (Safari): open the address, tap Share, then "Add to Home Screen".

3) YOUR DATA
   - Progress, streaks and edits are saved on that phone only. They do not sync between
     phones. Use menu > "Export updated spreadsheet" to save a copy as .xlsx.
   - Menu > "Load a different spreadsheet" swaps in a new task list. It reads the
     columns by their headers (Category, Task, Notes, Importance, FrequencyDays,
     LastCompleted, CompletionCount, Weight). The sheet's values replace the app's.
   - Clearing the browser's site data for the app deletes progress. Export first.

4) UPDATING THE APP
   Upload the new folder over the old one. Phones pick up the new version the next time
   the app is opened while online.

Files: index.html (the app), manifest.webmanifest + icons/ (install details),
sw.js (offline support), fonts/ and vendor/ (fonts and the spreadsheet library).
