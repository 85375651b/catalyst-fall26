---
title: Add your final project to the members page
date: 2026-12-06
---

Your profile can now link to your final project. Add it before or after Demo Day so people can find what you built.

1. On your fork's GitHub page, click **Sync fork**, then **Update branch**. In your `catalyst-fall26` folder, run `git checkout main`, `git pull`, and `git checkout -b add-project`.
2. Open `members/<your-netid>.json` and add a `"project"` line with a link to your project. A live site is best, but the GitHub repo works too. Everyone on your team can use the same link. Put a comma at the end of the line above it, but not on the new line:

   ```json
   "github": "alexbell",
   "project": "https://yale-study-spots.vercel.app"
   ```

3. Commit, push and open a pull request. Once a lead merges it, a **Final project** link shows up under your name.

Each teammate opens their own pull request for their own file. Stuck? See [Changing or removing your profile](https://github.com/eliboug/catalyst-fall26/blob/main/CONTRIBUTING.md#changing-or-removing-your-profile), or ask in the GroupMe.
