# Udaan Maharashtra website

A single static page (`STMS-AI-My-Journey.html`) served by nginx as the home page.

| Environment | Branch    | Coolify app                 |
|-------------|-----------|-----------------------------|
| Staging     | `staging` | `udaanmaharashtra-staging`  |
| Production  | `main`    | `udaanmaharashtra-website`  |

## Making a change

1. `git checkout staging`, edit, commit, `git push`.
2. Redeploy the staging app in Coolify and check the staging site.
3. Release: `git checkout main`, `git merge staging`, `git push`.
4. Redeploy the production app.
