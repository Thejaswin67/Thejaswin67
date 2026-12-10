# Setup — Thejaswin67 animated GitHub profile

## 1. Create the profile repository
Create a **public** repository named exactly `Thejaswin67` under the GitHub account `Thejaswin67`.
This special repository name is required for GitHub to display its README on your profile.

## 2. Upload the project
Upload the contents of this ZIP to the repository root, preserving the `.github/workflows/` and `assets/` folders.
Commit the files.

## 3. Enable GitHub Actions
Open the repository's **Actions** tab. If GitHub asks, enable workflows.
Open **GitHub-Profile-3D-Contrib** and choose **Run workflow** once.
The workflow is also scheduled to run daily at 18:00 UTC.

The workflow follows the upstream project's documented setup:
https://github.com/yoshi389111/github-profile-3d-contrib

## 4. Project repository links
The supplied resume names ThinkBoard and Gwen but did not include their GitHub URLs.
Edit the Projects table in `README.md` and add the correct repository links when you have them.

## 5. Updating assets and SVGs
The character images, sampled selfie-video frames and local font files are embedded in the SVGs as Base64, so the artwork does not depend on external image/font hosts. The original prepared PNG assets are also kept in `assets/`.
If GitHub shows an older image after an edit, increment the `?v=1` cache-buster in README.md (for example, `?v=2`).

## Compatibility notes
- The video selfie supplied for the hero is about four seconds long. Its sampled JPEG frames are embedded directly in `hero.svg` and cycled with SVG SMIL animation; no external video player or JavaScript is required.
- The first portrait image supplied had a checkerboard pattern baked into its pixels. The package includes a best-effort transparent cutout; inspect `assets/developer-portrait.png` before publishing if you want to refine any edge artifacts.
- GitHub README rendering supports a subset of SVG/CSS/SMIL behavior. Animations may render differently across browsers or GitHub's sanitization. Each SVG includes static content/fallback text so the profile remains readable if animation is not rendered.
- GitHub profile counts are not fabricated or hard-coded. Open the GitHub profile for authoritative live counts.
- The pointing illustration originally contains the placeholder word `yourhandle`; the footer SVG overlays it with `Thejaswin67`.
