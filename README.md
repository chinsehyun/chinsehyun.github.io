# Sehyun Chin · Academic Homepage

A dependency-free English academic homepage for GitHub Pages. No build step, package manager, or server-side code is required.

## Preview
Double-click `index.html` to open the homepage. The PDF on the CV button is the CV supplied by the owner on December 18, 2026, with the phone number removed and both email addresses preserved.

## Before publishing
- Review your name, affiliations, dates, association names, and project descriptions.
- Update the `github` value in the `PROFILE` object near the bottom of `index.html` with your actual `https://github.com/USERNAME`. The current address is https://github.com/chinsehyun; the link is hidden if the value is blank or invalid.
- The profile photo is extracted from your supplied CV as `profile.jpg`. Replace that file with a preferred public photo if needed.
- The two conference presentations are recorded using the conference names, since their exact paper titles, author lists, and publication URLs were not available. Add these details only after verifying them. The English association names are working translations.
- Keep ongoing projects distinct from accepted publications. Add an accepted publication by duplicating a publication entry, replacing its title, authors, venue and year, and adding actual PDF/code links.
- Review `CV.pdf` before publication. You can replace it with a preferred public CV PDF using the same filename. Retain only information you want publicly available.
- The homepage links to the first email address in the CV. Both emails are retained in the PDF; the phone number has been removed.

## Deploy to GitHub Pages
1. Create a **public** GitHub repository named `YOUR_USERNAME.github.io` (replace with your actual GitHub username).
2. Upload the contents of this folder, including `index.html`, `CV.pdf`, `profile.jpg`, `.nojekyll`, and this README, to the root of the repository.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**. Set branch to `main` and directory to `/(root)`, then save.
5. Wait for deployment to finish. Your user site will be available at `https://YOUR_USERNAME.github.io/`.
6. For future updates, commit and push the changed files. Pages will redeploy automatically.

Official GitHub documentation:
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

This website is a draft ready for review; it has not been deployed to your GitHub account.
