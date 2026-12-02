# Privacy

SnowDesk performs animation and behavior decisions locally. The application contains no analytics client, advertising SDK or account sign-in. Its desktop effects read window bounds, stacking order, Dock geometry and pointer movement. It uses Accessibility for focused-window and Dock geometry and for optional interactive event handling. Normal mode lets input pass through the overlay.

Preferences and custom themes are stored in the local user's defaults. JSON import and export operate on files chosen in system dialogs. Login item registration goes through macOS. Optional developer diagnostics written with the command-line diagnostics flag may include the local app path, PID, display geometry and permission status. Review diagnostics and images before sharing them.

You can disable interaction, turn off login startup or revoke access in System Settings. Quit from the menu-bar item to stop the overlay and monitoring. The app does not upload desktop captures.
