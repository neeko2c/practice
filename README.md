# practice

Challenge 1: Triggers, Variables, and Failure Handling

Create .github/workflows/01-basics.yml to learn how workflows react to different events and fail when a check breaks:
• Trigger on both push and workflow_dispatch (which adds a "Run workflow" button in the UI so you can trigger tests manually).
• Print built-in GitHub environment variables like ${{ github.actor }} and ${{ github.sha }}.
• Add a step that runs exit 1 to see how GitHub stops the pipeline and marks the commit red.

Challenge 2: Automated Testing & Linting on Pull Requests

Add a tiny Python or Node.js script (e.g., app.py with a simple math function and test_app.py) and create .github/workflows/02-pr-checks.yml:
• Set the trigger to on: [pull_request].
• Have the runner install dependencies and run pytest (or npm test).
• Open a branch, break the test intentionally, open a Pull Request, and watch GitHub block the merge until you push a fix.

Challenge 3: Docker Build & Push with Secrets

Create a simple Dockerfile in your repo, then create .github/workflows/03-docker.yml:
• Create a free Docker Hub account (or use GitHub's built-in ghcr.io).
• Save your username and access token under Settings > Secrets and variables > Actions in your repo.
• Use the official docker/login-action and docker/build-push-action to automatically build and tag your Docker image with the Git commit SHA every time you merge to main.

Challenge 4: Infrastructure as Code (terraform plan)

Create a simple main.tf file and .github/workflows/04-terraform.yml:
• Use hashicorp/setup-terraform@v3 to install Terraform on the runner.
• Run terraform fmt -check, terraform validate, and terraform plan automatically on every Pull Request.