# Copilot Agent Builder Knowledge Pack - GitHub Pages

This package contains a public-safe static GitHub Pages page for use as a public website knowledge source in Microsoft 365 Copilot Agent Builder.

## Files

- `index.html` - the public knowledge page. Upload this to the root of the repository.
- `.nojekyll` - keeps GitHub Pages deployment simple for a static HTML site.

## Recommended repository setup

1. Create a public GitHub repository, for example `copilot-agent-crafter-knowledge`.
2. Upload `index.html` and `.nojekyll` to the repository root.
3. Go to **Settings** > **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/(root)` folder.
6. Select **Save**.
7. Wait for GitHub Pages to publish the site.
8. Copy the GitHub Pages URL and add it to the **Knowledge** section of the Copilot agent.

## URL to add to Copilot Agent Builder

Use the Pages URL, not the raw GitHub file URL.

Recommended format:

```text
https://USERNAME.github.io/REPOSITORY-NAME/
```

This keeps the public website URL shallow enough for Agent Builder URL restrictions.

## Privacy reminder

Because this site is public, do not add internal ECU policy text, student information, staff information, confidential material, restricted service procedures, or organisation-only documents to this page.

Use this public page for general agent-building knowledge only.
