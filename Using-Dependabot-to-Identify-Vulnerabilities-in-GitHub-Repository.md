Dependabot will identify know vulnerabilities in dependent libraries within a repository.




Functionality is available in all public repos

EXAMPLE: Create the file .github/dependabot.yml

```YAML
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```


1. Create the .github directory if it doesn’t exist.
2. Add dependabot.yml inside it.
3. Commit and push to the default branch:




Dependabot will run on its own schedule, but you can also trigger it:

Go to Security → Dependabot or Insights → Dependency graph → Dependabot (depending on UI).
There should be an option like “Check for updates” or a “Run Dependabot” button for each configured ecosystem.

If you don’t see that, simply wait for the first scheduled run (e.g., the next day if you chose daily).




Dependabot will open pull requests in cdisc-org/cdisc-360i-notebooks such as:

“Bump numpy from 1.24.0 to 1.26.0”
“Bump actions/checkout from v3 to v4”

Your workflow:

Review the PR (changelog, compatibility, tests).
Merge when you’re satisfied.
Optionally configure branch protection and required checks so Dependabot PRs must pass tests before merging.