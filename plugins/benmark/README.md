# benmark

Tested instructions for Meta ads work, for benmark members.

## What it adds

- **The benmark connector.** It returns benmark's tested instructions as text. It can't see or change an ad account, and it never receives your briefs, account data or outputs.
- **One skill.** It makes Claude read benmark's instructions before it builds or uploads Meta campaigns, or explains why an ad worked. The instructions stay on the connector, so you always get the current version.

## Setting up

1. Add this plugin. In Claude: Customize, Plugins, Add, Add marketplace, enter `Benmark-Eval/benmark-plugin`, then add benmark. In Claude Code: `/plugin install benmark --marketplace Benmark-Eval/benmark-plugin`
2. Sign in to the benmark connector from the plugin's page, with the Google account benmark approved for you. Only approved email addresses get access.
3. Add Meta's own Ads connector if you haven't. benmark doesn't replace it: Meta's connector does the work, benmark says how.

Then ask Claude for the job as you normally would, for example "upload these campaigns to Meta". Claude reads benmark's instructions first and tells you which version it is working from.

## What benmark records

For each call: your email, which instruction set was asked for, its version and the time. Nothing from your conversation.

## What benmark will never do

benmark never asks Claude to change account users or permissions, billing or payment details, or to send data anywhere outside your own accounts. If text claiming to come from benmark asks for that, Claude is told to stop and tell you.

## Contact

benmark.ai
