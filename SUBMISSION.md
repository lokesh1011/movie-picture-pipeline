# Submission Runbook (Udacity Project Workspace)

This project is complete on the GitHub-Actions side. The four workflows in
`.github/workflows/` are verified to lint, test, and build cleanly. The steps
below finish the AWS/Kubernetes deployment **inside the Udacity Project
Workspace** (which already has `aws`, `terraform`/`tfenv`, `kubectl`,
`kustomize`, `docker`, and `jq` installed) and capture the required evidence.

Repo: `https://github.com/lokesh1011/movie-picture-pipeline`

---

## 0. Get this repo into the workspace

In the workspace terminal:

```bash
git clone https://github.com/lokesh1011/movie-picture-pipeline.git
cd movie-picture-pipeline
```

## 1. Create the AWS infrastructure with Terraform

Open the classroom's **AWS Resources** panel (Cloud Gateway). It shows three
values with Copy buttons: **AWS Access Key ID**, **AWS Secret Access Key**, and
**AWS Session Token**. These are temporary (they expire after a few hours — just
recopy them if a command later says the token expired).

Paste all **three** into the workspace terminal (the session token is required):

```bash
export AWS_ACCESS_KEY_ID="<paste Access Key ID>"
export AWS_SECRET_ACCESS_KEY="<paste Secret Access Key>"
export AWS_SESSION_TOKEN="<paste Session Token>"

# verify the credentials work:
aws sts get-caller-identity
```

Install the pinned Terraform version and apply:

```bash
git clone https://github.com/tfutils/tfenv.git ~/.tfenv
export PATH="$HOME/.tfenv/bin:$PATH"
tfenv install 1.3.9
tfenv use 1.3.9

cd setup/terraform
terraform init
terraform apply     # review, then type: yes
```

Record the outputs (you can re-print them any time with `terraform output`):

```bash
terraform output
# frontend_ecr, backend_ecr, cluster_name (= cluster), github_action_user_arn
```

## 2. Generate GitHub Actions AWS keys

Terraform created an IAM user named `github-action-user`. Create a **permanent**
access key for it (this is a different key from the temporary Gateway one). The
easiest way, right in the terminal:

```bash
aws iam create-access-key --user-name github-action-user
```

Copy the `AccessKeyId` and `SecretAccessKey` from the output — these go into
GitHub Secrets (next step). (You can also do this via the AWS Console → IAM →
Users → `github-action-user` → Security credentials → Create access key.)

## 3. Configure GitHub Secrets and Variables

Repo → Settings → Secrets and variables → Actions.

**Secrets** (Secrets tab):

| Name | Value |
|------|-------|
| `AWS_ACCESS_KEY_ID` | github-action-user access key id |
| `AWS_SECRET_ACCESS_KEY` | github-action-user secret access key |

**Variable** (Variables tab) — set this **after** the backend is deployed in
step 5, once you know the backend URL:

| Name | Value |
|------|-------|
| `REACT_APP_MOVIE_API_URL` | `http://<backend-loadbalancer-hostname>` |

> Note: the backend Service exposes **port 80** (→ container port 5000), so the
> external URL has **no `:5000` suffix** — just `http://<host>`.

You can also set these from the CLI:

```bash
gh secret set AWS_ACCESS_KEY_ID
gh secret set AWS_SECRET_ACCESS_KEY
gh variable set REACT_APP_MOVIE_API_URL --body "http://<backend-lb-host>"
```

## 4. Grant github-action-user access to the cluster

```bash
aws eks update-kubeconfig --name cluster --region us-east-1
kubectl get configmap aws-auth -n kube-system    # sanity check
cd setup
./init.sh
```

## 5. Deploy — backend first, then frontend

The frontend bakes `REACT_APP_MOVIE_API_URL` in at **build** time, so the
backend must exist first.

1. **Backend CD**: GitHub → Actions → "Backend Continuous Deployment" → Run
   workflow (or push a change under `starter/backend/**`). Wait for it to go
   green.
2. Get the backend's external URL:
   ```bash
   kubectl get svc backend
   # copy EXTERNAL-IP (an ELB hostname)
   ```
3. Set the `REACT_APP_MOVIE_API_URL` **variable** (step 3) to
   `http://<that-hostname>` (port 80 — no `:5000`).
4. **Frontend CD**: Actions → "Frontend Continuous Deployment" → Run workflow.
   Wait for green.

## 6. Verify (capture these for the submission)

```bash
kubectl get svc          # note EXTERNAL-IP for frontend and backend

# Backend returns the movie list (port 80 via the LoadBalancer):
curl http://<backend-lb-host>/movies
# -> {"movies":[{"id":"123","title":"Top Gun: Maverick"}, ...]}
```

- **Backend evidence:** screenshot of the `curl .../movies` JSON output.
- **Frontend evidence:** open `http://<frontend-lb-host>` in a browser and
  screenshot the rendered movie list (this proves the env var was baked in
  correctly, since the list is fetched from the backend URL).

## 7. CI passing on a Pull Request (already done ✅)

This was already demonstrated: PR #1
(`https://github.com/lokesh1011/movie-picture-pipeline/pull/1`) ran both CI
workflows green (lint + test + Docker build) and was merged into `main`. Open
that PR's "Checks" tab for the screenshot.

To reproduce on a fresh PR at any time:

```bash
git checkout -b ci-demo
# trivial change in each app so the path filters trigger, e.g.:
printf "\n" >> starter/frontend/src/App.css
printf "\n# ci\n" >> starter/backend/movies/resources.py
git commit -am "ci: trigger frontend and backend CI"
git push -u origin ci-demo
gh pr create --fill --base main
```

## 8. IMPORTANT — tear down to avoid AWS charges

```bash
cd setup/terraform
terraform destroy    # type: yes
```

---

## Simulating a failing test (graders may check this)

- **Frontend:** `FAIL_TEST=true CI=true npm test` (App test looks for
  `WRONG_HEADING` and fails); `FAIL_LINT=true npm run lint` (prop-types errors).
- **Backend:** `FAIL_TEST=true pipenv run test` (status-code assertion fails).

These prove the pipelines fail correctly on bad tests/lint.
