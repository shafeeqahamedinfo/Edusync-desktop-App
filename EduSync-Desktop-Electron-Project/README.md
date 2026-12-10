# EduSync Desktop – Electron

Wraps the existing EduSync PHP website in a Windows/Linux desktop window.
Live classrooms use native desktop fullscreen, including when the server is reached over HTTP.

Website: `https://edusyncacademic.xo.je`

## Requirements
- Node.js 20 LTS or newer
- npm
- Network access to the EduSync PHP server

## Install and run
```bash
npm install
npm start
```

## Windows installer
Run on Windows:
```bash
npm run dist:win
```
Installer output: `release/EduSync Setup 1.0.0.exe`

## Linux installers
Run on Linux:
```bash
npm run dist:linux
```
Outputs include an AppImage and Debian `.deb` package in `release/`.

Build each platform on its own OS for the most reliable result. Windows installer builds should be run on Windows; Linux builds on Linux. This project configures x64 targets.

## Change the server URL
Edit `START_URL` and `ALLOWED_HOST` in `src/main.js`.

## Troubleshooting
The desktop app connects to EduSync at `https://edusyncacademic.xo.je`. Ensure the device has internet access and that no firewall or proxy is blocking the domain. If the website URL changes, update `START_URL` and `ALLOWED_HOST` in `src/main.js` and rebuild.

## Security & Permissions
This is a desktop wrapper, not a rewrite of the website. The computer needs network access whenever EduSync is used. Geolocation (location) and media (camera) permissions are allowed only for `edusyncacademic.xo.je`. Notifications and native QR scanning may need additional implementation depending on the website.


## Custom EduSync logo

The supplied EduSync logo is installed as:
- `assets/icon.ico` for the Windows installer and app icon
- `assets/icon.png` for Linux application packaging

The installer and desktop application use this logo when rebuilt.
