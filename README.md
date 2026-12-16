# City Oil Loyalty — PWA Preview

This repository contains a mobile-first Progressive Web App interface for a demonstration.

## Files
- index.html — customer, staff, and admin prototype screens.
- manifest.webmanifest — installable app metadata.
- sw.js — offline cache for the interface shell.
- icons/icon-192.png — app icon.

## Enable GitHub Pages
Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. The first deployment may take a few minutes.

## Install
- iPhone: open the published site in Safari → Share → Add to Home Screen.
- Android: open it in Chrome → Install app (or Add to Home screen).

## Important
This is a prototype only. Data is stored in the current browser with localStorage. Role selection is not authentication or access control. Do not use it for real customer records or transactions.
A production system needs a secure central database/API, verified accounts, role permissions, audit logs, backups, and HTTPS hosting.
