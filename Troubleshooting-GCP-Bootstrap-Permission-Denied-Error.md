## Troubleshooting GCP Bootstrap Permission Denied Error

**Applies To:** `gcp-bootstrap-template` (Go version)

**Last Updated:** 2025-04-19

---

### Symptoms

When running the Go bootstrap program (`./gcp-bootstrap` or `go run .`), the execution fails early in the process, specifically during the project creation or description phase. The console output shows errors similar to:

```
WARNING: [user@example.com] does not have permission to access projects instance [your-project-id] (or it may not exist): The caller does not have permission. This command is authenticated as user@example.com which is the active account specified by the [core/account] property
...
ERROR: (gcloud.projects.describe) [user@example.com] does not have permission to access projects instance [your-project-id] (or it may not exist): The caller does not have permission. This command is authenticated as user@example.com which is the active account specified by the [core/account] property
...
ERROR] Bootstrap failed during project creation: failed to check project existence: command failed: gcloud projects describe your-project-id: exit status 1
Stderr: ERROR: (gcloud.projects.describe) [user@example.com] does not have permission to access projects instance [your-project-id] (or it may not exist): The caller does not have permission...
```

*(Replace `user@example.com` and `your-project-id` with the actual user and project ID from the logs).*

### Cause

The Google Cloud identity (user account) executing the bootstrap program lacks the necessary Identity and Access Management (IAM) permissions to perform the required actions, primarily:

1.  **`resourcemanager.projects.get`**: Needed to check if the target project already exists.
2.  **`resourcemanager.projects.create`**: Needed to create the new project if it doesn't exist.
3.  **(Potentially others later in script):** Permissions to link billing, enable APIs, create service accounts, etc.

**Important Context (No GCP Organization):** When operating **without** a formal GCP Organization structure, the permissions required to create new projects are often managed via roles assigned directly to the **Billing Account** that the new project will be linked to.

### Solution

The user account running the bootstrap script needs to be granted sufficient permissions. In a non-Organization setup, the most straightforward way to grant project creation rights tied to a specific billing account is usually via the **`Billing Account Administrator`** role.

**Required Role:** `roles/billing.admin` (Billing Account Administrator) granted **on the Billing Account** specified in `config.yaml`.

**Who Performs the Action:** This role must be granted by a user who *already has* administrative privileges on the target Billing Account (e.g., the user who created the billing account or another existing Billing Account Administrator). The user running the script typically cannot grant this permission to themselves.

**Methods to Grant the Role:**

**Method 1: Using `gcloud` CLI (Recommended for Scripting/Automation)**

Run the following command, authenticated as a user with permission to manage IAM on the billing account:

```bash
gcloud beta billing accounts add-iam-policy-binding YOUR_BILLING_ACCOUNT_ID \
  --member="user:USER_EMAIL_TO_GRANT_PERMISSION_TO" \
  --role="roles/billing.admin"
```

*   Replace `YOUR_BILLING_ACCOUNT_ID` with the actual Billing Account ID (e.g., `01FCBF-1G815A-828D41`).
*   Replace `USER_EMAIL_TO_GRANT_PERMISSION_TO` with the email address of the user who will run the bootstrap script (e.g., `user@gmail.com`).

**Method 2: Using GCP Console**

1.  Navigate to the **Billing** section in the Google Cloud Console.
2.  Select the correct Billing Account from the list or dropdown.
3.  In the Billing Account management panel (usually on the right side or accessible via a menu), find the **Permissions** or **Manage Principals / IAM** section.
4.  Click **"ADD PRINCIPAL"** or **"GRANT ACCESS"**.
5.  In the "New principals" field, enter the email address of the user who will run the bootstrap script.
6.  In the "Select a role" dropdown, search for and select **`Billing Account Administrator`**.
7.  Click **"SAVE"**.

**Propagation Time:** Allow 1-5 minutes for IAM permission changes to fully propagate across Google Cloud systems.

### Verification

After the `Billing Account Administrator` role has been granted and sufficient time has passed for propagation:

1.  Ensure the user running the script is correctly authenticated with `gcloud`.
2.  Re-run the bootstrap program: `./gcp-bootstrap` or `go run .`

The script should now successfully pass the project creation/description phase.

### Related Issues: Quota Project Warning

You might also see this warning in the output:

```
WARNING: Your active project does not match the quota project in your local Application Default Credentials file. This might result in unexpected quota issues.
```

While not the cause of the permission error, it's good practice to resolve this.

**Solution:** Run the following `gcloud` command (as the user running the script) to associate your user's Application Default Credentials (ADC) with a specific project for quota purposes:

```bash
# Replace YOUR_EXISTING_PROJECT_ID with an actual Project ID you have access to
gcloud auth application-default set-quota-project YOUR_EXISTING_PROJECT_ID
```

---