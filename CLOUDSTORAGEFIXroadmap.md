# Backblaze B2 Migration & Recruiter-Proofing Roadmap

## Phase 1: Backblaze B2 Setup
- [X] Create a Backblaze B2 account (no credit card required for the 10 GB free tier).
- [X] Create a new **Public** bucket (so browsers can load `<img>` tags directly via HTTPS without presigned URLs).
- [X] Note your bucket's **S3-Compatible Endpoint** (e.g., `s3.<region>.backblazeb2.com`) and **Region** (e.g., `us-west-004`).
- [X] Note your bucket's **Public URL format** (either the S3-style URL or Backblaze's Friendly URL `https://f00X.backblazeb2.com/file/<bucket-name>`).
- [X] Create an **Application Key** scoped specifically to this bucket with Read & Write permissions, and save the `keyID` and `applicationKey`.

## Phase 2: Backend Configuration & Code Updates
- [X] **Make public image URLs provider-agnostic (`config.py` & `models.py`)**
  - Add an optional `s3_public_url` setting in `config.py` so the app is not coupled to AWS's URL format.
  - Update the `User.image_path` property in `models.py` to build URLs using `s3_public_url` when set (falling back to the existing format if unset so tests continue working cleanly).
- [X] **Verify `boto3` + Backblaze B2 compatibility (`image_utils.py`)**
  - Note: Newer `boto3` versions (`1.43+` in `pyproject.toml`) send automatic request checksums by default, which can occasionally trip up S3-compatible providers like B2. Verify during testing whether `botocore.config.Config` needs checksum/addressing-style tweaks.
- [X] **Harden image deletion (`image_utils.py` / `routers/users.py`)**
  - Ensure `delete_profile_image` gracefully handles missing objects or storage errors (logging instead of crashing) so deleting a user or swapping an old AWS-era avatar doesn't throw a 500 error.

## Phase 3: Local Verification
- [X] Update local `.env` with the new Backblaze B2 values (`S3_BUCKET_NAME`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_ENDPOINT_URL`, and `S3_PUBLIC_URL`).
- [X] Run `uv run check_s3.py` to confirm upload and delete work against Backblaze B2.
- [X] Upload a test profile image locally and open the resulting `image_path` URL directly in a browser to verify public read access works (no 401/403).

## Phase 4: Frontend Recruiter-Proofing (`templates/`)
- [X] Add a clean `onerror` fallback to `/static/profile_pics/default.jpg` on avatar `<img>` elements in:
  - `templates/home.html` (both Jinja-rendered posts and the JS `createPostHTML` template)
  - `templates/post.html`
  - `templates/user_posts.html`
  - `templates/account.html`
- [X] This guarantees a recruiter never sees a broken image icon even if an old image reference goes missing.

## Phase 5: Tests (`tests/`)
- [X] Update `tests/conftest.py` if any new settings/env vars need test defaults.
- [X] Check `tests/test_users.py` (`test_upload_profile_picture`), specifically the `"s3" in data["image_path"]` assertion, and add/adjust tests for custom `s3_public_url` behavior if needed.
- [X] Run the full `pytest` suite and verify all tests pass with `moto`.

## Phase 6: Render Deployment & Data Sync
- [ ] Add/update the Backblaze B2 environment variables in the Render dashboard (`S3_BUCKET_NAME`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_ENDPOINT_URL`, `S3_PUBLIC_URL`).
- [ ] Push code changes to GitHub and deploy to Render.
- [ ] Sync existing seeded users in the live Render database so their `image_file` values point to real files in the new B2 bucket:
  - Either re-run `populate_db.py` (if wiping/re-seeding the live DB is okay) **or**
  - Upload the 5 `populate_images/` avatars to B2 and update only the existing seeded users without deleting live posts.

## Phase 7: Production Smoke Test
- [ ] Visit the live Render URL and confirm all homepage/post avatars load cleanly with 200 status codes.
- [ ] Log in, navigate to `/account`, upload a new profile picture, and verify it saves, displays, and persists across page reloads/redeploys.
- [ ] Check `/health` and browser DevTools console/network tab for zero 403/404 image errors.