# Deploy Vikram Daddy AI from GitHub

Status 29 Dec 2026: the Muse GitHub integration cannot create repositories
(403 Resource not accessible by integration on POST /user/repos), so Vikram
must create the private repository once, then Muse can push and deploy.

## One-time setup by Vikram (2 minutes)
1. github.com -> New repository -> name: Vikram-Daddy-AI -> Private -> Create
   (do not add README/.gitignore/license).
2. GitHub Settings -> Applications -> Muse (meta-muse-ai) -> Configure ->
   Repository access -> select Vikram-Daddy-AI -> Save.
3. Tell Nila "repo ready". Muse will push all code + docs in one snapshot
   commit, then enable deployment.

## Deployment
.github/workflows/pages.yml deploys to GitHub Pages on every push to main.
Note: GitHub Pages from a private repository requires a GitHub Pro/Team plan,
and the published Pages site is accessible to anyone with the link.
After the first successful workflow run the app link is:
https://vikramiranyan.github.io/Vikram-Daddy-AI/
(verify it loads before sharing; do not share outside the family)

## iPad
Open the link in Safari -> Share -> Add to Home Screen -> "Daddy AI".
Allow microphone. Tap once if Daddy asks, then he talks and listens.
