Atlantis Marketplace Homepage Updates

Files included:
- frontend/src/app/HomeClient.tsx
- frontend/src/components/layout/Navbar.tsx
- frontend/src/components/layout/Footer.tsx
- frontend/public/atlantis-logo.svg

Manual upload steps:
1. Download this ZIP and extract it at the root of your local MarketPlace-main clone.
2. Allow the extracted files to overwrite the existing files.
3. From the repository root, run:
   cd frontend
   npm ci
   npm run build
4. Commit and push:
   git add frontend/src/app/HomeClient.tsx frontend/src/components/layout/Navbar.tsx frontend/src/components/layout/Footer.tsx frontend/public/atlantis-logo.svg
   git commit -m "Redesign homepage with Atlantis FMCG visual identity"
   git push origin main

The local build was verified successfully before packaging.
