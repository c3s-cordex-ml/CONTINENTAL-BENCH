# Submit your evaluation outputs

Once you have evaluated your emulator with `ml-evaluation`, submit your evaluation bundles through the **Scoreboard web portal**:

- **Scoreboard Portal:** <!-- TODO: Add public Scoreboard URL -->

!!! note "Predictions stay at your centre"
    Raw model predictions never leave your centre—only the `ml-evaluation` summary artifacts and metadata are uploaded.

---

## 1. Register an account

1. Open the Scoreboard portal and go to the **Account** page (**Register** tab).
2. Complete the registration form:
   - **Full Name**
   - **Institutional Email**
   - **Institution / Organization**
   - **Why do you want to use this application?** (briefly describe your emulator, project, or evaluation purpose)
   - **Username** (minimum 3 characters) and **Password**
3. Submit the form. New accounts are created in **`IN_PROGRESS`** status and require administrator approval.
4. Wait for confirmation: an administrator will review your request and **contact you by email** once your account is approved (`ACCEPTED`). You will not be able to log in until your account is approved.

---

## 2. Sign in

Once your account has been approved:

1. Go to the **Account** page (**Sign In** tab).
2. Log in with your **Username** and **Password**.

---

## 3. Package your `ml-evaluation` outputs

Prepare an archive containing the `ml-evaluation` outputs for a single `(variable, season)` evaluation slice of your model (e.g., `tas` / `annual` for `CONTINENTAL-BENCH`):

- **Supported formats:** `.zip`, `.tar.gz`, or `.tgz`
- **Maximum archive size:** `512 MB`
- **Expected contents:**
  - `metrics_benchmark.json` (or `*_metrics_benchmark.json`) — scalar benchmark metrics
  - `metrics_*.zarr` — Zarr diagnostic stores containing the `value` variable (e.g., `*_field.zarr`, `*_series.zarr`, `*_month.zarr`)
  - Optional NetCDF diagnostics (`*.nc`, `quantile_var*.nc`)

For example, from your evaluation output directory:

=== "zip"

    ```bash
    zip -r eval_tas_annual.zip .
    ```

=== "tar.gz"

    ```bash
    tar -czvf eval_tas_annual.tar.gz .
    ```

!!! warning "Archive restrictions"
    Do not include symbolic links, hard links, or parent-directory (`..`) path references inside the archive—they will be rejected during upload validation.

---

## 4. Upload via the submission form

Go to the **Upload** page and complete the submission form:

| Field | Description |
|---|---|
| **Model Name** | Select one of your existing models, or choose **`+ New model...`** and enter a slug (must start with an alphanumeric character and use only letters, digits, `.`, `_`, or `-`). |
| **Version Tag** | Select an existing version (to add or update slices) or create a new tag (e.g., `v1.0.0`). |
| **Institution Name & Acronym** | Required when registering a new model. |
| **Domain** | Defined once per model: select **`CONTINENTAL-BENCH`** (or enter it under `+ New domain...`) when registering a new model; read-only when adding slices to an existing model. |
| **Season** | Select the evaluated season: `Annual`, `DJF`, `MAM`, `JJA`, or `SON`. |
| **Variable** | Select the evaluated variable (e.g., `pr`, `tas`, `tasmax`, `tasmin`, `hurs`, `psl`, `uas`, `vas`, `pr_tasmax`, `uas_vas`) or enter a custom variable. |
| **Visibility** | Choose `DRAFT` (visible only to you and admins, up to 4 per model), `PUBLISHED` (publicly visible on the scoreboard, 1 active per model), or `HIDDEN` (archived without deleting artifacts, up to 15 per model). |
| **Model and training description** | Brief summary of the model architecture, driving model, training period, and evaluation notes. |
| **Validation Bundle Archive** | Drag and drop (or browse for) your `.zip`, `.tar.gz`, or `.tgz` archive. |

### Submitting multiple variables or seasons

You can upload one variable/season at a time into the **same model and version tag**:

- Uploading a new `(variable, season)` slice automatically merges it into the existing version.
- If an entry already exists for the exact same `(model, version, season, variable)`, the form will ask you to confirm **overwriting** that slice.

---

## 5. Review and manage your submissions

From the **Account** page you can:

- Inspect all models and versions you own.
- Change version visibility (`DRAFT` ↔ `PUBLISHED` ↔ `HIDDEN`). Promoting a new version to `PUBLISHED` automatically moves the previous `PUBLISHED` version to `DRAFT`.
- Delete individual versions or models if needed.

Don't forget to also prepare your model configuration files for [reproducibility](reproducibility.md).
