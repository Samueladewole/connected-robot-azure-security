# Decision log

One entry per decision, written when it is made.

## D-001: Budget alert before deploying anything
- **Date:** 1 January 2027
- **Decision:** Set a 100 SEK (about 10 USD) budget on the subscription, alerting at 50% and 100%, before creating any resource.
- **Why:** Cost is a security signal as well as a money problem. A resource I forget to destroy, or a leaked credential someone uses to run compute, shows up first as unexpected spend. The guardrail has to exist before the risk does, not after the first surprise bill.
- **Alternative considered:** Relying on remembering `terraform destroy`. Rejected: that is a procedure that depends on a person, not a control. A budget alert keeps working when I forget.

## D-002: Secret-safe .gitignore as the first file
- **Date:** 1 January 2027
- **Decision:** Commit a `.gitignore` blocking Terraform state, `.tfvars`, private keys, certificates and `.env` before any other file, and test it with `git check-ignore`.
- **Why:** Terraform state and device keys can hold secrets, and anything committed stays in git history even if deleted later. Preventing it is cheaper than cleaning it up.
- **Alternative considered:** Adding ignore rules when the first sensitive file appears. Rejected: that relies on noticing in time, which is how secrets usually leak.

## D-003: Public repo with no client name
- **Date:** 1 January 2027
- **Decision:** Publish the lab publicly, describing the system generically as a connected milking robot.
- **Why:** A public repo is evidence I can show and discuss. Naming a real company would imply client work that did not happen.
- **Alternative considered:** A private repo. Rejected: it cannot be shown to an interviewer.

## D-004: Lab subscription and region
- **Date:** 1 January 2027
- **Decision:** Use an Azure free-trial subscription with the spending limit left on, in the swedencentral region.
- **Why:** The spending limit stops resources when the trial credit is used, so the card on file cannot be charged without a deliberate upgrade. Cost risk is capped by design, with the 100 SEK budget alert as an early warning before the cap. Sweden Central keeps lab data in the EU and close to me.
- **Alternative considered:** Pay-as-you-go. Rejected: no hard cap, so a forgotten resource becomes a real bill. The 30-day trial window also sets a deadline for finishing the labs.
