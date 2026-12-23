## Biometric Client

A Frappe app that turns biometric device punches into **Employee Checkin** records.

Punches are posted to an HTTP endpoint, stored in the **Biometric Data Staging** doctype, and converted to Employee Checkins by a scheduled job. The app also has a partial integration with a ZKBioTime server.

```
Device or sync script ──POST──> Biometric Data Staging ──scheduled job──> Employee Checkin
```

### Requirements

- Python 3.10 or later
- Frappe and ERPNext, version 15 or 16
- [Frappe HR (hrms)](https://github.com/frappe/hrms), which provides Employee Checkin, Shift Type and Shift Assignment

ERPNext and Frappe HR are not declared as dependencies of this app, so install them on the site first.

### Installation

Use the branch that matches your Frappe version:

| Frappe version | Branch |
| --- | --- |
| 15 | `version-15` |
| 16 | `version-16-hotfix` |

```bash
cd ~/frappe-bench
bench get-app --branch version-15 https://github.com/Aakvatech-Limited/biometric-client
bench --site your-site.local install-app biometric_client
bench --site your-site.local migrate
```

The scheduler must be enabled for punches to be processed automatically:

```bash
bench --site your-site.local enable-scheduler
```

### Setup

For each employee, set **Attendance Device ID (Biometric/RF tag ID)** on the Employee record to the ID used on the device. This is the only setup the upload flow needs. Biometric Client Settings applies only to the ZKBioTime integration.

### Uploading punches

```
POST /api/method/biometric_client.biometric_client.api.upload_bulk_biometric_data
```

> **Security:** this endpoint accepts requests without authentication. Anyone who can reach it can submit punches. Restrict access to it, for example with an IP allowlist on your reverse proxy.

The body is a JSON array:

```bash
curl -X POST "https://your-site.example.com/api/method/biometric_client.biometric_client.api.upload_bulk_biometric_data" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "attendance_device_id": "1001",
      "timestamp": "2026-01-15 08:02:11",
      "punch_type": "IN",
      "device_id": "MAIN-GATE"
    }
  ]'
```

| Field | Required | Notes |
| --- | --- | --- |
| `attendance_device_id` | Yes | Must match the Employee's Attendance Device ID |
| `timestamp` | Yes | ISO format. Any UTC offset is dropped, not converted, so send the site's local time |
| `punch_type` | Yes | `IN`, `OUT`, `AUTO` or an empty string |
| `device_id` | No | Up to 100 characters. Leave it out if unknown; do not send `null` |
| `status` | No | Leave it out. New records default to `Pending` |

Frappe wraps the result in `message`:

```json
{
  "message": {
    "success": true,
    "message": "Processed 1 unique records successfully. Duplicates skipped: 0. Failed: 0",
    "details": { "success": [], "failed": [], "duplicates": [] }
  }
}
```

In a real response, each list in `details` holds the affected records.

- A record is a duplicate if the same `attendance_device_id`, `timestamp` and `device_id` is already staged or appears earlier in the batch.
- A batch can partly succeed with HTTP 200, so always check `details.failed`.
- HTTP 400 means the request was invalid, or nothing was added and at least one record failed.

### Processing

Pending records are processed every hour on version 15 and every 20 minutes on version 16. To run it immediately, open the Biometric Data Staging list and click **Sync Now**. **View Summary** shows counts by status for the last 7 days, plus totals by device.

| Status | Meaning |
| --- | --- |
| Pending | Waiting to be processed. A record that raises an error stays Pending and is retried |
| Processed | Employee Checkin created |
| Duplicate | The employee already has a checkin at that exact time |
| Ignored | No employee has that Attendance Device ID |

`IN` and `OUT` are copied to the checkin's Log Type. `AUTO` and empty punch types leave it blank.

A daily job emails counts of that day's Pending, Ignored and Processed records to users with the System Manager or HR Manager role. It needs a default outgoing Email Account.

### Reports

- **Employee with Shift Assignment and Attendance Record**: submitted attendance that falls within an active shift assignment.
- **Employee with Shift but No Attendance Data**: days within an active shift assignment that have no submitted attendance, marked as Holiday, Weekend (Sunday) or Missing Attendance. Covers up to 40 days from the start date.

Both reports only include shift assignments that have an end date.

### ZKBioTime integration (partial)

In **Biometric Client Settings**, enter the server URL without a trailing slash, the user name and the password. Click **Get Token**, then save. **Fetch Departments**, under **Biometric Actions**, lists the departments on the server.

Known limitations:

- **Get Transactions** and **Make Employee Checkin** do not work in a standalone install. They need the `Transactions Log` and `Transaction Fetch Log` doctypes, which this app does not include, and they contain function calls whose arguments do not match.
- **Start Attendance Sync**, **Transaction Report** and **Show Employees** use a department name that is hard-coded in the source. Attendance sync also needs a `biometric_id` custom field on Employee, which this app does not create.
- The **Enable Auto** options have no scheduled jobs behind them.
- The password is stored in a plain Data field. Use a dedicated ZKBioTime account with limited permissions.

### Troubleshooting

| Problem | What to check |
| --- | --- |
| Records stay Pending | The scheduler and workers are running, then the Error Log for "Biometric Log Processing Error" |
| Records are Ignored | Set the employee's Attendance Device ID, then change the records back to Pending. Ignored records are not retried |
| Checkins have a blank Log Type | The device is sending `AUTO` or an empty `punch_type` |

### Development

```bash
bench --site your-test-site.local set-config allow_tests true
bench --site your-test-site.local run-tests --app biometric_client
```

Pull requests run tests, pre-commit, Semgrep and dependency audit checks. To backport a merged pull request, add a `backport-to-<branch>` label.

### License

MIT
