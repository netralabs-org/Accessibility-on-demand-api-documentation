## Using a tenant master key

A **tenant master key** belongs to a tenant, not to a user. It lets a parent tenant (for example a reseller) call the API on behalf of its **child tenants**, without creating a key for each child.

| Key type | Can do |
|---|---|
| **Customer** master key | Process files for its own tenant, and manage its Users and Admins |
| **Reseller** master key | Manage Users, Admins and tenants. **Cannot process files for its own tenant**, only for its child tenants |
| Any master key | Act for its child tenants, if this permission has been granted by AOD |

**Format:** `aod-tmk-` followed by 64 characters. Send it exactly like a normal API key:

```
Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx
```

### How to get a tenant master key

<!-- TODO: replace with the real flow -->

1. Log in at **<https://app.accessibilityondemand.ai/login>** with your your **Admin** or **Super Admin** account.
    ![AOD login page with email and password fields](../docs/images/api-key-1-login.png)
2. On the dashboard, click the **profile icon** in the top-right corner to open the menu.

   ![Dashboard with an arrow pointing to the profile icon in the top-right corner](../docs/images/api-key-2-profile-icon.png)

3. Click **Profile**.
    ![DropDwon with an arrow pointing to the profile icon in the top-right corner](../docs/images/api-key-2-profile-section.png)
4. Click **Generate Tenant Master Key**.
    ![DropDwon with an arrow pointing to the profile icon in the top-right corner](../docs/images/api-key-2-tmk-genrate-copy.png)
5. The tenant master key is generated and copied to your clipboard. Store it somewhere safe.

> ⚠️ **Generating a new key replaces the old one.** If a key was already generated, clicking **Generate** again creates a new key, and the old key stops working immediately. Update every application that uses the old key.

> ⚠️ **Keep your master key private.** It can act for every child tenant. Never publish it or share it in screenshots or support tickets. If it is exposed, rotate it right away.

### How it works

- Add a child's `tenant_id` to a request, and it runs as that child tenant's **Super Admin**. Files, batches and credits belong to the child tenant, not to the master key's own tenant.
- If you leave out `tenant_id`, the request runs as the master key's own tenant.
- **Reseller master keys can't process files for their own tenant.** They must always send a child tenant's `tenant_id`. Without it, the request is rejected with `403 PERMISSION_DENIED`.
- `tenant_id` is only for master keys. Normal user API keys can't use it.
- `tenant_id` is a 24-character hexadecimal tenant ID.

**A request for a child tenant succeeds only if all of these are true:**

1. The tenant is a child of the master key's tenant.
2. The parent tenant is allowed to act for child tenants ( Permission given by AOD.Off by default)
3. The child tenant allows processing on its behalf (on by default).
4. The child has an active Super Admin.


### Where to send `tenant_id` for each endpoint

| # | Endpoint | How to send `tenant_id` | Required? |
|---|---|---|---|
| 1 | `POST /files/upload/` | Form field | Required for Reseller keys |
| 2 | `POST /files/upload-from-url/` | JSON body field | Required for Reseller keys |
| 3 | `GET /files/status/{file_id}` | Query parameter `?tenant_id=` | Optional |
| 4 | `POST /jobs/` | JSON body field | Optional <!-- TODO: confirm --> |
| 5 | `GET /jobs/{job_id}` | Query parameter `?tenant_id=` | Optional <!-- TODO: confirm --> |
| 6 | `POST /report/` | JSON body field | Optional <!-- TODO: confirm --> |
| 7 | `GET /report/{job_id}` | Query parameter `?tenant_id=` | Optional <!-- TODO: confirm --> |
| 8 | `POST /files/re-upload/{file_id}` | Optional JSON body field | Optional |

> Use the **same** `tenant_id` for every step of one file's lifecycle (upload → status → job → report). A file belongs to the tenant it was uploaded for, so calls with a different `tenant_id` won't find it.

### Examples

**1. Upload files for a child tenant**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/files/upload/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -F "files=@/path/to/sample.pdf" \
  -F "tenant_id=6a100cfc6688d9dccece50a7"
```

**2. Upload from signed URLs for a child tenant**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/files/upload-from-url/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "sign_urls": ["https://your-signed-url-1"],
    "tenant_id": "6a100cfc6688d9dccece50a7"
  }'
```

**3. Check upload status**

```
curl -X GET "https://api.accessibilityondemand.space/api/v1/files/status/aaa950240561cd149157e054?tenant_id=6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

**4. Start a processing job**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/jobs/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "file_id": "aaa950240561cd149157e054",
    "level": 1,
    "tenant_id": "6a100cfc6688d9dccece50a7"
  }'
```

**5. Check a job**

```
curl -X GET "https://api.accessibilityondemand.space/api/v1/jobs/JOB_ID_HERE?tenant_id=6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

**6. Request a score report**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/report/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "file_id": "aaa950240561cd149157e054",
    "tenant_id": "6a100cfc6688d9dccece50a7"
  }'
```

**7. Get the score report**

```
curl -X GET "https://api.accessibilityondemand.space/api/v1/report/JOB_ID_HERE?tenant_id=6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

**8. Re-upload a failed file**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/files/re-upload/aaa950240561cd149157e054" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{ "tenant_id": "6a100cfc6688d9dccece50a7" }'
```

The responses are the same as for normal keys. See [Section 9](#9-full-examples-for-every-endpoint-curl--responses).

### Using `config.json`

If you use the ready-made code, add one optional field to `config.json`:

```
{
  "api_key": "aod-tmk-xxxxxxxxxxxxxxxx",
  "tenant_id": "6a100cfc6688d9dccece50a7"
}
```

Leave `tenant_id` blank to act as the master key's own tenant. <!-- TODO: only if the sample code reads this field -->

### Errors specific to master keys

**Reseller master key without `tenant_id` — `403 Forbidden`**

```
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Reseller accounts can't process files for their own tenant. Provide a child tenant's id in `tenant_id` to process files on its behalf.",
    "details": []
  },
  "request_id": "...",
  "timestamp": "..."
}
```

**Tenant is not a child of the master key's tenant — `403 Forbidden`**

```
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Tenant is not accessible with this master key",
    "details": []
  },
  "request_id": "...",
  "timestamp": "..."
}
```

| Situation | Status | Message |
|---|---|---|
| Reseller key without `tenant_id` | 403 | Reseller accounts can't process files for their own tenant... |
| Tenant isn't your child | 403 | Tenant is not accessible with this master key |
| Parent can't act for child tenants | 403 | This tenant is not allowed to act on behalf of child tenants |
| Child hasn't allowed processing on its behalf | 403 | Child tenant has not allowed processing on its behalf |
| Child has no active Super Admin | 403 | No super admin configured for this tenant |
| Processing level not enabled | 403 | Processing level N is not enabled for this account |
| `tenant_id` used with a normal user key | 403 | tenant_id is only allowed with a tenant master key |
| Malformed `tenant_id` | 422 | Request validation failed (`tenant_id`) |
| Invalid or revoked master key | 401 | Invalid tenant master key |

### FAQ

**Q: What is a tenant master key?**
> A key starting with `aod-tmk-` that belongs to a tenant. It lets a parent tenant act for its child tenants. See [Using a tenant master key](#using-a-tenant-master-key).

**Q: My Reseller key says I must provide a child tenant. Why?**
> Reseller accounts can't process files for their own tenant. Add the child's `tenant_id` to the request.

**Q: Whose credits are used when I act for a child?**
> The child tenant's credits. <!-- TODO: confirm -->

**Q: I get "Tenant is not accessible with this master key".**
> The `tenant_id` isn't a child of the master key's tenant. Check the ID.

**Q: I get "Child tenant has not allowed processing on its behalf".**
> The child tenant has turned this permission off. Ask the child tenant's admin to enable it.

**Q: I can't find a file I uploaded for a child.**
> Pass the same `tenant_id` you used for the upload on every later call for that file.