# NEXO Username Finder

A responsive, static GitHub Pages website for generating four-character Discord username ideas.

## Features
- Letters-only generator (e.g. `nexo`)
- Letters + numbers generator (e.g. `n3xo`)
- Generate up to 500 unique ideas per batch
- Copy one username or copy all
- Download generated ideas as a `.txt` file
- Mobile-friendly black and purple interface
- No backend, API key, login, or account credentials required

## Important limitation: availability checking

This project **does not check live Discord username availability**. Discord does not offer a public, unauthenticated endpoint intended for bulk username-availability checks. The site therefore never labels generated names as “Available”.

Do not add user tokens, passwords, login cookies, or other account credentials to a public frontend. Do not use self-bots or bypass Discord rate limits. Only add availability functionality if Discord provides an explicitly permitted method for your use case.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a new repository on GitHub, for example `nexo-username-finder`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish the site. Your website URL will appear in the Pages section.

## Disclaimer
NEXO Username Finder is an unofficial community tool and is not affiliated with Discord.
