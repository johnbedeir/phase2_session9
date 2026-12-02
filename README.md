# Session 9: Continuous Integration with GitHub Actions

## Goal

Create a simple Continuous Integration pipeline that:

1. Tests a small Flask application.
2. Builds a Docker image.
3. Tags the image with the Git commit.
4. Pushes trusted builds from `main` to Docker Hub.

This session covers CI only. It does not deploy the application to a server.

## What Is Continuous Integration?

Continuous Integration means developers merge small changes frequently and an
automated pipeline checks every change.

The pipeline provides fast feedback:

```text
Code change
    |
Automated tests
    |
Docker build
    |
Publish trusted image
```

If a test or build fails, the image is not published.

## Project Structure

```text
Phase2_Session9/
├── .github/
│   └── workflows/
│       └── ci.yml
├── tests/
│   └── test_app.py
├── app.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

Use `Phase2_Session9` as the root of its GitHub repository. GitHub only
discovers workflows from `.github/workflows` at the repository root.

## Application Endpoints

- `/` returns the application message and image version.
- `/health` returns the health status used by Docker.

## Run the Tests Locally

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the test dependencies and run the tests:

```bash
pip install --requirement requirements-dev.txt
python -m pytest --verbose
```

## Build and Run Locally

Build the image:

```bash
docker build \
  --build-arg APP_VERSION=local \
  --tag phase2-session9-app:local \
  .
```

Run the container:

```bash
docker run --rm --name session9-app -p 8000:8000 phase2-session9-app:local
```

Test it from another terminal:

```bash
curl http://localhost:8000/
curl http://localhost:8000/health
```

Stop it with `Ctrl+C`.

## Prepare Docker Hub

1. Sign in to [Docker Hub](https://hub.docker.com/).
2. Create a public repository named `phase2-session9-app`.
3. Open **Account settings > Personal access tokens**.
4. Create an access token with **Read & Write** permission.
5. Copy the token immediately and store it safely.

Do not place the token in the workflow file or commit it to Git.

## Add GitHub Secrets

Open the GitHub repository and go to:

**Settings > Secrets and variables > Actions**

Add these repository secrets:

- `DOCKERHUB_USERNAME`: the Docker Hub username
- `DOCKERHUB_TOKEN`: the Docker Hub access token

The workflow uses these secrets only in the publishing job.

## Pipeline Triggers

The workflow runs for:

- Pull requests targeting `main`
- Pushes to `main`
- Manual runs from the GitHub Actions page

Pull requests run the tests and Docker build but do not publish an image.

Pushes to `main` and manual runs execute all three jobs.

## Pipeline Jobs

### 1. Test

The `test` job:

1. Checks out the code.
2. Installs Python.
3. Installs application and test dependencies.
4. Runs the unit tests.

### 2. Build

The `build` job runs only after the tests pass.

It builds the Docker image without logging in or publishing. This proves that
the Dockerfile remains valid for pull requests and main-branch changes.

### 3. Publish

The `publish` job runs only after the test and build jobs pass.

It:

1. Logs in to Docker Hub securely.
2. Creates immutable and human-friendly tags.
3. Builds the production image.
4. Pushes the tags to Docker Hub.

## Image Tags

Successful publishing creates:

- `latest`
- `sha-XXXXXXX`, using the short Git commit SHA

For example:

```text
YOUR_DOCKERHUB_USERNAME/phase2-session9-app:latest
YOUR_DOCKERHUB_USERNAME/phase2-session9-app:sha-a1b2c3d
```

The SHA tag identifies the exact source commit used to build the image.
Deployment pipelines should prefer the SHA tag because it does not change.

## Run the Workflow

1. Commit the project.
2. Push a feature branch.
3. Open a pull request targeting `main`.
4. Observe that tests and the Docker build run.
5. Merge the pull request.
6. Observe that the image is published from `main`.

The workflow can also be started manually from:

**GitHub > Actions > Application CI > Run workflow**

## Pull the Published Image

Replace `YOUR_DOCKERHUB_USERNAME`:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/phase2-session9-app:latest
docker run --rm -p 8000:8000 \
  YOUR_DOCKERHUB_USERNAME/phase2-session9-app:latest
```

Open <http://localhost:8000> or use `curl`.

## Security and CI Notes

- Docker Hub credentials are stored in GitHub Secrets.
- Pull requests do not receive publishing credentials.
- Publishing occurs only after tests and the Docker build pass.
- The container runs as a non-root user.
- The image contains runtime dependencies but not test files.
- The image SHA tag provides traceability to the source commit.
- The pipeline does not deploy anything. Deployment belongs to CD.

## Student Exercises

1. Break a test and confirm that the build and publish jobs do not run.
2. Add a `/version` endpoint and test it.
3. Find the Git commit corresponding to a published SHA image tag.
4. Add a Docker image security-scanning job before publishing.
