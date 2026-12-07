# Print Request Management

Android print-request app backed by a PHP API and local MySQL database.

## Database

Start MySQL, then import `database/mobileapp.sql` using phpMyAdmin.

The script creates database `printer=123Printer@` with `users`, `print_requests`, and `auth_tokens`. The API uses `127.0.0.1`, database `printer`, MySQL user `root`, and an empty password by default. Override with `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASS` if needed.

## Accounts

From the sign-in page, choose **Create account** and enter full name, username, role, ID, and password:

- **Staff**: ID must look like `STF07`; the database role is `staff_requester`.
- **Print Operator**: ID must look like `OP07`; the database role is `print_operator`.

IDs and usernames must be unique. Passwords must have at least eight characters. Sign in with either the username or the registered ID. A print operator can also create a staff requester from the operator dashboard.

On an active job, choose **Open PDF** to read the document in the app one page at a time. Choose **Download PDF** only when you want a copy saved to Downloads.

## Start the local API

For local development, connect the phone and computer to the same Wi-Fi, then run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start-local-api.ps1
```

The local API listens on port `8000`. Find the computer's current Wi-Fi IP with:

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -match 'Wi-Fi|Wireless' }
```

The Android app is currently configured to use `http://printrequestmanagement.getenjoyment.net/api/`. Its health check is `http://printrequestmanagement.getenjoyment.net/api/health.php`. Do not use `/api/config.php` as an app endpoint: it contains server configuration and is intentionally not exposed. The domain's HTTPS certificate currently fails hostname validation, so the app uses HTTP until the server certificate is fixed. Configure a valid TLS certificate on the hosting server and then change the app API constant to `https://printrequestmanagement.getenjoyment.net/api/`.

For local testing instead, change the Android `API` constant in `app/src/main/java/rw/mobileapp/printrequest/MainActivity.java` to `http://<COMPUTER-WIFI-IP>:8000/api/` and rebuild. If Windows Firewall blocks local access, open PowerShell as Administrator and run `.\allow-phone-api-firewall.ps1`; this allows port 8000 from the local subnet only.

The development server exposes only allowlisted API routes. Do not expose it to the public internet.

## Role permissions

- **Staff requester (`staff_requester`)** can submit PDF print jobs, check their own job statuses, and edit or cancel their own pending jobs. Every new job starts as `pending`. Editing updates the job details and can optionally replace its PDF; jobs cannot be edited once an operator starts processing them.
- **Print operator (`print_operator`)** can see active jobs with requester names, download/open uploaded PDFs, move jobs only from `pending` to `in_progress` and then to `ready`, view cancelled jobs in the separate cancelled-history list, and register staff requesters.

## Build

Open the project in Android Studio or build the APK:

```powershell
.\gradlew.bat assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

The Android launcher icon uses the printer image from `app/src/main/res`; replace the launcher PNGs and adaptive foreground if you want to use a different image.
