# Cybersecurity Field Notes

A static GitHub Pages blog by James Davis IV. There is no package install or build command. The header contains a shared Hits.sh image badge for an approximate site-wide page-view count, beginning December 29, 2026 (not unique visitors or historical data). All current pages use the same badge URL. The homepage embeds the shared public reader discussion (GitHub Discussions #1) through Giscus. Readers sign in to GitHub to post, and James can moderate comments in GitHub. All posts link to the homepage comment section.

## Preview

Unzip the archive and open `index.html` in your browser. Click the lab write-up to open the full post.

## Publish

1. Sign in to GitHub and create a public repository named `YOUR-USERNAME.github.io` (use your exact GitHub username). If you already have that repository, review its current contents before replacing anything.
2. Upload the **unzipped files** into the repository root and commit to `main`. Preserve the `posts/` folder and `.nojekyll` file. Do not upload the ZIP itself.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, and save.
4. When GitHub Pages finishes deploying, open the URL shown in Settings → Pages and test the homepage and first post.

[GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)

## Write the next post

Copy `posts/entra-intune-labs.html` to a new descriptive filename. Replace its title, description, section contents and in-post links, then add a card for the new article in `index.html`. Shared styles are in `style.css`.

## Before publishing

The site is public. If you add lab screenshots later, crop or redact account names, tenant identifiers, access tokens, passwords and sensitive configuration. Use only screenshots from a lab you are authorized to share.
