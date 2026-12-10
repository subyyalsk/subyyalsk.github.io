# Deploy your personalized GitHub portfolio

## Before publishing
- In `index.html`, find `const GITHUB_USERNAME = '';` and enter your actual GitHub username between the quotes. The live repository explorer can also be configured in the browser, but the source constant is needed to make it automatic for every visitor.
- Review the overlapping Bank Alfalah, Code Creators and freelance NetEx dates and confirm whether the CV's current roles are still current. The two CVs disagree on the C-Square start month, so the portfolio uses 2020.
- Verify the chosen public email (from your banking CV) and decide whether to publish your certificate. It is embedded in the HTML; your phone and full CVs are not included.
- Confirm you are permitted to name the client projects and share CV-reported metrics. Remove or anonymize anything confidential.
- Planned AI projects are not completed implementations. Update only after you have evidence and genuine repository links.

## GitHub Pages website
1. Create a public repository named `YOUR_USERNAME.github.io` (replace YOUR_USERNAME with your actual GitHub username).
2. Upload `index.html` to the repository root on `main` and commit it.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. Open `https://YOUR_USERNAME.github.io/` after GitHub reports successful deployment.
5. Add that URL to your GitHub profile website field and LinkedIn Featured section.

The page uses native HTML/CSS/JS, includes the certificate image, and requires no build system. Public repository loading needs internet access to GitHub's REST API and is limited to the most recent 100 public repositories; rate limits can apply. No API tokens are needed.

## GitHub profile README
1. Create a separate public repository whose name exactly matches your GitHub username.
2. Upload the supplied `README.md` to its root and commit it.
3. On GitHub, pin your actual best repositories. Do not create empty repos solely to imply that the planned AI projects are completed.
4. Add your website link to the README after the site goes live.

## Suggested first repository to build
Start with `voiceops-ai` using synthetic SIP traces, call detail records and incident runbooks. Include a working demo, architecture diagram, setup guide, tests, security assumptions and evaluation results once measured. Follow with `voicebridge-ai`, `cx-agent-orchestrator` and `finops-reliability-copilot`.

The package is not deployed to your account; GitHub username and account access were not provided.
