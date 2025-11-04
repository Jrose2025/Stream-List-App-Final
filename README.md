# StreamList React App (Vite) - Final Package

## Run locally
1. Unzip the package.
2. In the project folder run:
   ```bash
   npm install
   npm run dev
   ```

   If running powershell run the following commands:
   ```Powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   npm install
   npm run dev
```
3. Open the local URL printed by Vite (e.g., http://localhost:5173).

## Features
- Home (Search via OMDb API, Save for Later, Edit/Delete history, Purchase redirect to Cart)
- Cart (pre-fill from Home, purchase workflow, add saved items to cart)
- Movies (shows purchased movies)
- About (app description)
- PWA manifest and simple service worker for offline caching of shell and icons

## Notes
- OMDb API key is embedded for demo purposes. For production, move API calls to a server proxy.