Assumed setup: -debug argument active

**Error log**
1. Launch the game, at the main menu, close the error log during launch and proceed to select a country, then throw the second error log popup in a site like [DiffChecker](https://www.diffchecker.com/), ideally do this process first with the `main` branch, then repeat it for the branch you're testing, so you don't have to switch back for the next steps.
2. Do a diff check between the two error logs, if there is a preventable increase, the dev has not put enough effort in their self-check, leave a comment about that, I'd ignore the PR for a few days after to discourage slacking.
3. Results: On code PRs, error log only confirms no surface level mistakes have been made, when only new GFX is implemented, it and the list of changed files together are often enough to confirm this was correctly done, except for the occasional misconfigured portrait that leads to smurfs.

**Diff**

Checking the files changed tab mainly serves to check for common code errors, though if you see weird/illogical content rewards/triggers, you could leave notes on those too.
Common code errors visible in the diff may include:
* A new focus icon being defined, but a shine equivalent missing.
* Copy pasting errors when new characters are added, such as an idea token that doesn't seem to match the name of the character.
* A decision or event being added with triggers that could be achieved in a more performance-optimized way.
* Seemingly unrelated code ending up in the diff due to mistakes in conflict resolving/when the author was switching branches, this happens rarely but is a serious issue when it goes unnoticed.

Additionally, small errors like unnecessary OR and AND blocks could be commented on to make sure the PR maker doesn't confuse the logic of triggers in the future (OR is default within NOT scopes, everywhere else AND is default).

**In-game**
* Major content reworks like trees should always be playtested at least partially, ideally play at least one path and potentially ask playtesters to play the others if necessary. The point is to judge the content quality and to visually, and using the error log, check for mistakes.
* When significant art is removed/replaced it may be nice to do a before/after comparison.