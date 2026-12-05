# West Coast Fishing Report

Automated daily fishing-intelligence report for the marine coasts of California, Oregon, and Washington.

## Goals

- Report **all marine species** with credible current activity.
- Highlight tuna, California yellowtail, white seabass, salmon, marlin, and swordfish.
- Capture what was caught, where, who reported/caught it, trip context, and catch per angler when possible.
- Explain likely environmental drivers using contemporaneous SST, chlorophyll, wind, waves, tides, currents, and lunar context.
- Keep reported facts separate from model inference.
- Rank the next seven days by region only after a marine-safety screen.
- Preserve daily raw observations for later backtesting and species-specific models.

## Data policy

Only free public sources whose terms permit automated access are used. SportfishingReport.com data is excluded unless written authorization or a licensed API is obtained. The pipeline never invents exact catch locations from landing totals.

## Status

GitHub Actions builds, archives, and sends the brief through Google Apps Script. The primary schedule is 6:05 a.m. Pacific. If the email and an active run are both missing, a backup can create exactly one `fishing-delivery-recovery/YYYY-MM-DD` branch for the current Pacific date.

All delivery entry points share one concurrency group. The workflow writes a durable claim to `main` before contacting the mail gateway, so a rerun, a delayed schedule, or a timeout cannot automatically resend that edition. A claim is not proof of delivery. Verify the exact subject in Gmail before any manual action; if a claimed edition did not arrive, investigate the original run, do not delete the claim or blindly retry.
