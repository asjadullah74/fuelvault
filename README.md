# FuelVault

A lightweight inventory and sales tracker for Shayan's supplement store.

## Run locally

Open `index.html` in a browser. No build step or package installation is needed.

## Deploy to Vercel

Import this folder as a new Vercel project and deploy it with the default static-site settings. The root `index.html` is the app entry point.

## Data storage

Products and sales are saved in the current browser's local storage. This version has no server or account system, so its records are not shared across browsers or devices. Clearing browser data will remove those records. For shared access or reliable backups, connect the app to a database and add authentication before using it as the store's sole record system.
