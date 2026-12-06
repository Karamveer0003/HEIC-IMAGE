
## Installer Exit Codes

This application uses an Inno Setup installer.

| Exit Code | Meaning |
|---|---|
| 0 | Installation completed successfully |
| 1 | Setup failed to initialize |
| 2 | User cancelled before installation |
| 3 | Fatal error during preparation |
| 4 | Fatal error during installation |
| 5 | User cancelled during installation |
| 7 | Setup determined installation cannot proceed |
| 8 | Setup cannot proceed and a system restart is needed |

Any non-zero exit code indicates that setup did not complete successfully.
