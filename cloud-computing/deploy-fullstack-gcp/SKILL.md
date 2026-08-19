---
name: deploy-fullstack-gcp
description: >
  Deploy a Vite/React frontend and FastAPI backend to Google Cloud using
  Firebase Hosting, Cloud Run, Cloud Storage, and Vertex AI. Use this skill
  when deploying a lightweight full-stack AI application to GCP, especially
  for prototypes, hackathons, and ML-enabled web applications.
---

# Deploy a Full-Stack AI Application to Google Cloud

## Purpose

Use this skill to deploy an application with the following architecture:

    Browser
       |
       v
    Firebase Hosting
       |
       | HTTPS
       v
    Cloud Run
       |
       v
    FastAPI
       |
       +-------------------+
       |                   |
       v                   v
    Cloud Storage       Vertex AI
    datasets/files      Gemini/models

The deployment should keep application compute, persistent storage, and AI
services separated.

Prefer managed services over manually maintained virtual machines unless the
application explicitly requires VM-level control.

---

# 1. Prerequisites

Required local tools:

- Google Cloud CLI (`gcloud`)
- Firebase CLI (`firebase`)
- Node.js / npm
- Python
- `uv`

Verify:

    gcloud --version
    firebase --version
    node --version
    npm --version
    uv --version

Authenticate the Google Cloud CLI:

    gcloud auth login

Initialize/select the desired project:

    gcloud init

Verify:

    gcloud config get-value project

For local Python programs using Google Cloud client libraries, configure
Application Default Credentials:

    gcloud auth application-default login

Important distinction:

    gcloud auth login
        -> authenticates the gcloud CLI

    gcloud auth application-default login
        -> provides Application Default Credentials (ADC)
           to local application code

Never hard-code Google Cloud credentials into application source code.

---

# 2. Project and Billing

Prefer a dedicated Google Cloud project for the application.

Example:

    techjam-2026

Check billing:

    gcloud billing projects describe $(gcloud config get-value project)

If billing is not enabled, list available billing accounts:

    gcloud billing accounts list

Then link the appropriate account:

    gcloud billing projects link PROJECT_ID \
      --billing-account=BILLING_ACCOUNT_ID

Do not assume that Google One or Google Drive storage provides Google Cloud
billing or Cloud Storage capacity.

---

# 3. Cloud Storage

Use Google Cloud Storage (GCS) for:

- datasets
- processed datasets
- checkpoints
- model artifacts
- generated outputs
- large application files

Do not store large ML datasets in Git repositories.

Create a regional bucket close to the application's compute.

Example for Singapore:

    gcloud storage buckets create gs://BUCKET_NAME \
      --location=asia-southeast1

Recommended object-prefix structure:

    gs://BUCKET_NAME/
        datasets/
            raw/
            processed/
        checkpoints/
        models/
        outputs/

Test upload:

    echo "Hello Cloud" > test.txt
    gcloud storage cp test.txt gs://BUCKET_NAME/

List objects:

    gcloud storage ls gs://BUCKET_NAME/

Read a text object without downloading it:

    gcloud storage cat gs://BUCKET_NAME/test.txt

Remember:

    gs://...

is a Google Cloud Storage URI, not a conventional public HTTP URL.

---

# 4. FastAPI Backend

Recommended structure:

    backend/
        main.py
        requirements.txt
        .python-version

Example dependencies:

    fastapi
    uvicorn[standard]
    google-cloud-storage
    google-genai

Create an environment with uv:

    uv venv --python 3.13
    uv pip install -r requirements.txt

Run locally:

    uv run uvicorn main:app --reload

Do not assume that packages listed in `requirements.txt` are already installed.

Verify a package when necessary:

    uv pip show google-cloud-storage

Verify imports:

    uv run python -c "from google.cloud import storage; print('ok')"

---

# 5. Accessing GCS from FastAPI

Example:

    from fastapi import FastAPI
    from google.cloud import storage

    app = FastAPI()

    BUCKET_NAME = "your-bucket"

    @app.get("/")
    def root():
        return {"status": "ok"}

    @app.get("/storage-test")
    def storage_test():
        client = storage.Client()
        bucket = client.bucket(BUCKET_NAME)
        blob = bucket.blob("test.txt")

        return {
            "content": blob.download_as_text()
        }

Do not explicitly embed service-account keys.

`storage.Client()` should use Application Default Credentials.

Locally:

    ADC -> developer credentials

On Cloud Run:

    ADC -> Cloud Run service account

This allows the same application code to run locally and in production.

---

# 6. Vertex AI / Gemini Integration

Enable Vertex AI:

    gcloud services enable aiplatform.googleapis.com

Prefer the current Google Gen AI SDK for Gemini integrations.

Example:

    from google import genai
    from google.genai.types import HttpOptions

    @app.get("/ai-test")
    def ai_test():
        client = genai.Client(
            vertexai=True,
            project="PROJECT_ID",
            location="global",
            http_options=HttpOptions(api_version="v1"),
        )

        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents="Reply with exactly: Hello from Vertex AI",
        )

        return {"response": response.text}

When `vertexai=True`, prefer Google Cloud authentication through ADC rather
than API keys.

---

# 7. CORS

A locally running Vite frontend and a Cloud Run backend are different origins.

Example:

    frontend:
    http://localhost:5173

    backend:
    https://SERVICE.run.app

Configure FastAPI CORS explicitly:

    from fastapi.middleware.cors import CORSMiddleware

    app.add_middleware(
        CORSMiddleware,
        allow_origins=[
            "http://localhost:5173",
            "https://YOUR_FIREBASE_SITE.web.app",
        ],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

Prefer explicit production origins rather than `*`.

When a frontend domain changes, update CORS and redeploy the backend.

---

# 8. Enable Cloud Run Build Services

Before source deployment:

    gcloud services enable \
      run.googleapis.com \
      cloudbuild.googleapis.com

Source deployment follows approximately:

    source code
        |
        v
    Cloud Build
        |
        v
    Buildpacks
        |
        v
    container image
        |
        v
    Artifact Registry
        |
        v
    Cloud Run

---

# 9. Cloud Build IAM

New Google Cloud projects may use the Compute Engine default service account
for Cloud Build.

Determine the current build service account:

    gcloud builds get-default-service-account

If source deployment fails because the build service account lacks required
permissions, grant the Cloud Run Builder role:

    gcloud projects add-iam-policy-binding PROJECT_ID \
      --member="serviceAccount:SERVICE_ACCOUNT_EMAIL" \
      --role="roles/run.builder"

Do not confuse:

    developer Google account

with:

    Google Cloud service account

A human user's permissions do not automatically transfer to Cloud Build or
Cloud Run.

Grant only the permissions required by the workload.

---

# 10. Python Buildpack Version Compatibility

Cloud Run source deployment may inspect:

    .python-version

If the selected Buildpack does not support that Python version, deployment
will fail during the build stage.

Typical error:

    invalid Python version specified

Inspect:

    cat .python-version

Use a Python version supported by the active Cloud Run Buildpack.

For example:

    echo "3.13" > .python-version

Keep the local environment aligned:

    rm -rf .venv
    uv venv --python 3.13
    uv pip install -r requirements.txt

Verify:

    uv run python --version

Always test locally after changing runtime versions.

---

# 11. Deploy FastAPI to Cloud Run

Deploy from source:

    gcloud run deploy SERVICE_NAME \
      --source . \
      --region asia-southeast1 \
      --allow-unauthenticated

Use `--allow-unauthenticated` only when the API is intentionally public.

Successful deployment returns a URL similar to:

    https://SERVICE-NUMBER.asia-southeast1.run.app

Test:

    curl https://SERVICE_URL/

Then test GCS:

    curl https://SERVICE_URL/storage-test

Then test Vertex AI:

    curl https://SERVICE_URL/ai-test

Expected architecture:

    Internet
       |
       v
    Cloud Run
       |
       v
    FastAPI
       |
       +------> GCS
       |
       +------> Vertex AI

At this point the developer machine is not part of the runtime data path.

---

# 12. Cloud Run Logging

For local errors, inspect the terminal running Uvicorn.

For deployed errors:

    gcloud run services logs read SERVICE_NAME \
      --region asia-southeast1 \
      --limit 50

For live debugging, use the appropriate Cloud Run log tailing command
available in the installed gcloud version.

When the frontend reports HTTP 500, inspect backend logs rather than relying
only on the browser error message.

---

# 13. Create the Vite/React Frontend

Create:

    npm create vite@latest frontend

Recommended choices:

    Framework: React
    Language: JavaScript or TypeScript
    Linter: ESLint

Install:

    cd frontend
    npm install

Run:

    npm run dev

Typical local origin:

    http://localhost:5173

Example API call:

    const API_BASE =
      "https://YOUR_CLOUD_RUN_SERVICE.run.app";

    async function testAI() {
      const response = await fetch(`${API_BASE}/ai-test`);
      const data = await response.json();
      console.log(data);
    }

Use browser DevTools:

    Console
        -> application-level JavaScript errors/data

    Network
        -> HTTP request, status, headers, response, CORS

---

# 14. Build the Frontend

Create a production build:

    npm run build

Vite normally outputs:

    dist/

Verify that the production build succeeds before deploying.

---

# 15. Enable Firebase on an Existing GCP Project

Firebase projects are backed by Google Cloud projects, but an existing GCP
project may not yet be registered with Firebase.

If:

    firebase projects:list

does not show the desired project, add Firebase to the existing Google Cloud
project using the Firebase Console.

Do not create a second cloud project merely because Firebase CLI cannot see
the existing GCP project.

The desired architecture is:

    Google Cloud Project
        |
        +-- Cloud Run
        +-- Cloud Storage
        +-- Vertex AI
        |
        +-- Firebase
            +-- Hosting

---

# 16. Initialize Firebase Hosting

Authenticate:

    firebase login

Initialize:

    firebase init hosting

Recommended answers:

    Project:
        Use an existing project

    Public directory:
        dist

    Configure as a single-page app:
        Yes

    GitHub automatic deployment:
        No initially

If Firebase asks:

    File dist/index.html already exists. Overwrite?

choose:

    No

The existing `dist/index.html` is generated by Vite and should not be
replaced by Firebase's sample page.

---

# 17. Deploy the Frontend

Build immediately before deployment:

    npm run build

Deploy:

    firebase deploy --only hosting

Firebase Hosting will provide a public HTTPS URL such as:

    https://PROJECT.web.app

After deployment, add this production origin to FastAPI's CORS configuration
and redeploy Cloud Run.

---

# 18. Final Architecture

The resulting application should resemble:

                         Google Cloud Project

    Browser
       |
       | HTTPS
       v
    Firebase Hosting
       |
       | API requests
       v
    Cloud Run
       |
       v
    FastAPI
       |
       +--------------------------+
       |                          |
       v                          v
    Cloud Storage             Vertex AI
       |                          |
    datasets/files             Gemini
    checkpoints                ML APIs
    model artifacts

Key separation:

    Firebase Hosting
        -> frontend delivery

    Cloud Run
        -> application/backend compute

    Cloud Storage
        -> persistent object storage

    Vertex AI
        -> AI inference and training services

---

# 19. Deployment Checklist

Before considering deployment complete, verify:

- `gcloud` points to the intended project.
- Billing is enabled on that project.
- Required APIs are enabled.
- Cloud Storage bucket is in the intended region.
- Backend dependencies install successfully.
- Local ADC works.
- FastAPI works locally.
- GCS access works locally.
- Vertex AI access works locally.
- Cloud Build service account has required permissions.
- Python Buildpack version matches `.python-version`.
- Cloud Run deployment succeeds.
- Cloud Run can access GCS.
- Cloud Run can access Vertex AI.
- Vite production build succeeds.
- Firebase is attached to the intended GCP project.
- Firebase Hosting uses `dist`.
- Existing Vite `dist/index.html` is not overwritten.
- Firebase Hosting deployment succeeds.
- Production frontend origin is allowed by backend CORS.
- Browser Network panel shows successful frontend-to-backend requests.

---

# 20. Troubleshooting Rules

## `ModuleNotFoundError`

Check that execution and installation use the same environment:

    uv pip show PACKAGE
    uv run python -c "import PACKAGE"

Prefer:

    uv run uvicorn main:app --reload

over invoking a globally installed `uvicorn`.

## HTTP 404

Verify the exact FastAPI route.

These are different:

    /storage-test
    /storage_test

Inspect:

    http://localhost:8000/docs

or:

    curl http://localhost:8000/openapi.json

## HTTP 500

Inspect Uvicorn or Cloud Run logs.

## CORS errors

Verify that the browser's exact origin appears in `allow_origins`.

## Cloud Build `PERMISSION_DENIED`

Identify the build service account and verify IAM roles.

## Buildpack Python errors

Inspect `.python-version` and use a version supported by the selected builder.

## GCS permission errors

Identify the runtime service account and grant only the necessary Storage
permissions.

## Vertex AI permission errors

Verify:

- Vertex AI API is enabled.
- ADC/service identity is correct.
- the runtime identity has the required Vertex AI permissions.

---

# 21. Engineering Principles

Follow these principles when extending the deployment:

1. Keep data out of Git.
2. Keep credentials out of source code.
3. Prefer ADC and service identities.
4. Separate storage from compute.
5. Treat Cloud Run instances as disposable.
6. Store durable artifacts in GCS.
7. Use managed AI services when appropriate.
8. Keep frontend and backend deployment independent.
9. Test locally before cloud deployment.
10. Grant IAM permissions to workloads, not merely to human users.
11. Prefer reproducible dependency and runtime versions.
12. Inspect logs and HTTP traffic before guessing at failures.
