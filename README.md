# ViewTest

A personal Instagram post URL validation and request-tracking dashboard.

## Features
- Responsive dark dashboard.
- Client-side validation for HTTPS Instagram post and Reel URLs.
- Browser-local request history (up to 30 entries).
- Manual GitHub Actions workflow that validates the URL and creates a downloadable JSON report.

## Setup
1. In repository **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/(root)`.
2. Open the published Pages URL.
3. To create a validation report, open **Actions → ViewTest request validation → Run workflow**.
4. Enter the URL and quantity. Download the report artifact after the workflow completes.

## Important
This project does not generate, buy, deliver, or increase Instagram views. It does not bypass cooldowns or platform restrictions. A successful workflow means only that the URL format passed validation.

## Privacy
- No GitHub token is embedded in the frontend.
- Request history stays in the current browser's local storage.
- The workflow report does not include the submitted URL.
- The repository is public at the time of this update. Do not commit tokens, private URLs, or personal data; make the repository private if you intend to keep project records confidential.

## Files
- `index.html` — dashboard.
- `.github/workflows/process.yml` — manual URL-validation workflow.
