## Using a tenant master key

A **tenant master key** belongs to a tenant, not to a user. It lets a parent tenant (a Reseller or a Customer) call the API on behalf of its **child tenants**, without creating a key for each child.

| Key type | Can do |
|---|---|
| **Customer** master key | Process files for its own tenant. Create Users and Admins for its own tenant and its child tenants <!-- TODO: confirm "own tenant" --> |
| **Reseller** master key | Create tenants, Users and Admins for its child tenants. **Cannot process files for its own tenant** |
| Any master key | Act for its child tenants, if AOD has granted this permission to the tenant |

**Format:** `aod-tmk-` followed by 64 characters. Send it exactly like a normal API key:

```
Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx
```

**Base URL:** `https://api.accessibilityondemand.space/api/v1`

[⬆ Back to the API documentation](../readme.md)

---

### How to get a tenant master key

Log in with your **Admin** or **Super Admin** account, open **Profile**, and click **Generate Tenant Master Key**. For the step-by-step guide with screenshots, see [How to generate a tenant master key](./tenant-master-key.md).

> ⚠️ **Generating a new key replaces the old one.** If a key was already generated, clicking **Generate** again creates a new key, and the old key stops working immediately. Update every application that uses the old key.

> ⚠️ **Keep your master key private.** It can act for every child tenant. Never publish it or share it in screenshots or support tickets. If it is exposed, generate a new key right away.

---

### How it works

- Add a child's `tenant_id` to a request, and it runs as that child tenant's **Super Admin**. Files, batches and credits belong to the child tenant, not to the master key's own tenant.
- If you leave out `tenant_id`, the request runs as the master key's own tenant.
- **Reseller master keys can't process files for their own tenant.** They must always send a child tenant's `tenant_id`. Without it, the request is rejected with `403 PERMISSION_DENIED`.
- `tenant_id` is only for master keys. Normal user API keys can't use it.
- `tenant_id` is a 24-character hexadecimal tenant ID.

**A request for a child tenant succeeds only if all of these are true:**

1. The tenant is a child of the master key's tenant.
2. AOD has granted the master key's tenant the permission to act for its child tenants.
3. The child tenant allows processing on its behalf (on by default).
4. The child has an active Super Admin.
5. The processing level you request is enabled for the child account.

---

### Where to send `tenant_id`

| # | Method | Endpoint | How to send `tenant_id` | Required? |
|---|---|---|---|---|
| 1 | POST | `/files/upload/` | Form field | Required for Reseller keys |
| 2 | POST | `/files/upload-from-url/` | JSON body field | Required for Reseller keys |
| 3 | GET | `/files/status/{file_id}` | Query parameter `?tenant_id=` | Required for Reseller keys |
| 4 | POST | `/jobs/` | JSON body field | Required for Reseller keys |
| 5 | GET | `/jobs/{job_id}` | Query parameter `?tenant_id=` | Required for Reseller keys |
| 6 | POST | `/report/` | JSON body field | Required for Reseller keys |
| 7 | GET | `/report/{job_id}` | Query parameter `?tenant_id=` | Required for Reseller keys |
| 8 | POST | `/files/re-upload/{file_id}` | Optional JSON body field | Required for Reseller keys |

> Use the **same** `tenant_id` for every step of one file's lifecycle (upload, status, job, report). A file belongs to the tenant it was uploaded for, so calls with a different `tenant_id` won't find it.

---

### File and report examples

Replace `aod-tmk-xxxxxxxxxxxxxxxx` with your master key and the example `tenant_id` with your child tenant's ID.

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

The responses are the same as for normal keys. See [Section 9](../readme.md#9-full-examples-for-every-endpoint-curl--responses).

---

## Managing tenants, users and credits

These endpoints use the same header as the file endpoints. What a master key may do depends on its tenant's role (see the table at the top of this page).

| # | Method | Endpoint | What it does |
|---|--------|----------|--------------|
| 1 | GET | `/tenants/` | List tenants |
| 2 | POST | `/tenants/` | Add a tenant |
| 3 | PUT | `/tenants/{tenant_id}` | Update a tenant |
| 4 | DELETE | `/tenants/{tenant_id}` | Delete a tenant |
| 5 | GET | `/user` or `/user/{tenant_id}` | List the users of your own tenant, or of a child tenant |
| 6 | GET | `/admins` or `/admins/{tenant_id}` | List the admins of your own tenant, or of a child tenant |
| 7 | POST | `/user` | Add a user or an admin |
| 8 | PATCH | `/user/{user_id}` | Update a user |
| 9 | DELETE | `/user/{user_id}` | Delete a user |
| 10 | POST | `/credit/assign` | Assign credits to a child tenant, or take them back |

> **Scope:** with a master key you can only manage your **own tenant and its child tenants**. Any other tenant or user is rejected with `403 PERMISSION_DENIED`. <!-- TODO: confirm this applies to every endpoint above -->

---

### Add a tenant

`POST /tenants/`

Creates a new tenant under the master key's tenant. Only **Reseller** master keys can add tenants. <!-- TODO: confirm the parent is taken from the key -->

> **Same-role tenants:** a tenant can only create a tenant with its own role if AOD has enabled this for it. Otherwise the request is rejected with `403`: "You are not allowed to add <ROLE>".

**Request**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/tenants/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example Tenant",
    "role": "CUSTOMER",
    "status": "Active",
    "contact_name": "Jane Doe",
    "contact_email": "jane@example.com",
    "contact_phone": 13242344242,
    "credits": 10
  }'
```

**Fields**

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Tenant name (not empty) |
| `role` | yes | `RESELLER` or `CUSTOMER` |
| `status` | yes | `Active` or `Inactive` |
| `contact_name` | yes | Primary contact name |
| `contact_email` | yes | Primary contact email |
| `contact_phone` | yes | Primary contact phone (number) |
| `credits` | yes | Starting credits, 0 or more |
| `contact_title`, `dba_name` | no | Text, default `""` |
| `address_line1`, `address_line2`, `city`, `state`, `country`, `postal_code` | no | Address, default `""` |
| `contract_start`, `contract_end` | no | Contract dates as text, default `""` |
| `billing_contact_name`, `billing_contact_email`, `billing_contact_phone` | no | Billing contact, default `""` |
| `current_price_per_credit`, `default_msrp_per_credit` | no | Numbers, default `0.0` |
| `total_credits_purchased` | no | Number, default `0` |
| `estimated_monthly_volume`, `estimated_current_backlog` | no | Numbers, default `0` |

> Unknown fields are rejected with `422`. Fields such as `notes`, `permissions`, `pricing_tier_id` and `parent_tenant_id` are **not accepted**.

**Success** <!-- TODO: paste a real response -->

**Errors:** `403` (not allowed, or "You are not allowed to add <ROLE>"), `409` <!-- TODO: duplicate tenant or contact? -->, `422` (missing or invalid field).

---

### Update a tenant

`PUT /tenants/{tenant_id}`

Replaces a tenant's details. This is a full update, so send every required field.

```
curl -X PUT "https://api.accessibilityondemand.space/api/v1/tenants/6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example Tenant",
    "status": "Active",
    "contact_name": "Jane Doe",
    "contact_email": "jane@example.com",
    "contact_phone": 13242344242
  }'
```

**Required:** `name`, `status`, `contact_name`, `contact_email`, `contact_phone`.

**Optional:** `dba_name`, `contact_title`, `address_line1`, `address_line2`, `city`, `state`, `country`, `postal_code`, `contract_start`, `contract_end`, `billing_contact_name`, `billing_contact_email`, `billing_contact_phone`, `current_price_per_credit`, `default_msrp_per_credit`, `estimated_monthly_volume`, `estimated_current_backlog`.

`role` and credits can't be changed here. Use [Assign or take back credits](#assign-or-take-back-credits) to change credits. Unknown fields are rejected with `422`.

**Response**

```
{ "data": "Tenant Updated successfully" }
```

> This response and the one for deleting a tenant contain only `data`. They don't include `success`, `request_id` or `timestamp`.

---

### Delete a tenant

`DELETE /tenants/{tenant_id}`

```
curl -X DELETE "https://api.accessibilityondemand.space/api/v1/tenants/6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

**Response**

```
{ "data": "Deleted successfully!" }
```

<!-- TODO: what happens to the tenant's users, files and credits? Can a tenant with children be deleted? -->

---

### List tenants

`GET /tenants/`

```
curl -X GET "https://api.accessibilityondemand.space/api/v1/tenants/" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

**Response**

```
{
  "success": true,
  "data": [
    {
      "_id": "6a100cfc6688d9dccece50a7",
      "name": "Example Tenant",
      "role": "CUSTOMER",
      "status": "Active",
      "contact_name": "Jane Doe",
      "contact_email": "jane@example.com",
      "contact_phone": 13242344242,
      "credits": 10,
      "total_credits_purchased": 100
    }
  ],
  "message": null,
  "request_id": "...",
  "timestamp": "..."
}
```

| Field | Meaning |
|---|---|
| `_id` | The tenant's ID. Use it as `tenant_id` in other calls |
| `name`, `dba_name` | Tenant name and "doing business as" name |
| `role` | `RESELLER` or `CUSTOMER` |
| `status` | `Active` or `Inactive` |
| `contact_*`, `billing_contact_*` | Contact details |
| `address_line1`, `address_line2`, `city`, `state`, `country`, `postal_code` | Address (may be empty) |
| `contract_start`, `contract_end` | Contract dates (may be empty) |
| `credits` | Current credit balance |
| `total_credits_purchased` | Credits bought over time |
| `current_price_per_credit`, `default_msrp_per_credit` | Pricing |
| `estimated_monthly_volume`, `estimated_current_backlog` | Estimates |
| `notes` | Free text (may be empty) |

<!-- TODO: say whether this returns only your own tenant and its children, and whether results are paged -->

---

### List users and admins

```
curl -X GET "https://api.accessibilityondemand.space/api/v1/user/6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"

curl -X GET "https://api.accessibilityondemand.space/api/v1/admins/6a100cfc6688d9dccece50a7" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"

curl -X GET "https://api.accessibilityondemand.space/api/v1/admins" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

`GET /user/{tenant_id}` and `GET /admins/{tenant_id}` take the tenant's ID in the path. 

**Which tenant's users or admins?**

| Request | Returns |
|---|---|
| `GET /user/{tenant_id}` | The users of that tenant |
| `GET /admins/{tenant_id}` | The admins of that tenant |
| `GET /user` | The users of **your own tenant** (the tenant the master key belongs to) |
| `GET /admins` | The admins of **your own tenant** |

`tenant_id` must be your own tenant or one of your child tenants. To list your own tenant, leave the ID out of the URL. Don't send the word `None`.

<!-- TODO: paste real responses and add a field table -->

---

### Add a user or admin

`POST /user`

Creates a **User** (`"role": "USER"`) or an **Admin** (`"role": "ADMIN"`) in a tenant. With a master key, both **Reseller** and **Customer** keys can create users and admins in their **child tenants**: set `tenant_id` to the child's ID.

> **Scope:** `tenant_id` must be your own tenant or one of your child tenants. A tenant outside your hierarchy is rejected with `403 PERMISSION_DENIED`.

> **Reseller tenants themselves can't have users.** You can't create a User in a Reseller tenant, including your own if you are a Reseller. Create it in a Customer child tenant instead. The error is: "Reseller accounts can't create users. Users can only be created under a customer tenant." <!-- TODO: confirm whether ADMIN can be created in a Reseller tenant -->

**Request: add a user in a child tenant**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/user" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "6a100cfc6688d9dccece50a7",
    "name": "Jane Doe",
    "title": "Accessibility Lead",
    "status": "Active",
    "email": "jane@example.com",
    "phone": "+911234567890",
    "credits": 0,
    "role": "USER"
  }'
```

**Add an admin in a child tenant:** send the same request with `"role": "ADMIN"`.

**Fields**

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Full name (not empty) |
| `status` | yes | `Active`, `Inactive`, `Pending` or `Suspended` |
| `email` | yes | A valid email address. Must be unique |
| `phone` | yes | Phone number as text (not empty) |
| `role` | yes | `USER` or `ADMIN` |
| `tenant_id` | no | 24-character ID of the tenant the user belongs to. With a master key, send the child tenant's ID. <!-- TODO: say what happens when omitted --> |
| `title` | no | Job title, default `""` |
| `credits` | no | Starting credits, 0 or more, default `0` |

Unknown fields are rejected with `422`.

**Errors**

| Status | When |
|---|---|
| 403 | Reseller tenant, or the tenant isn't yours or a child's |
| 404 | Tenant not found |
| 409 | A user with this email already exists |
| 422 | Empty name, invalid email, negative credits, malformed `tenant_id`, unknown field |

---

### Update a user

`PATCH /user/{user_id}`

Send only the fields you want to change.

```
curl -X PATCH "https://api.accessibilityondemand.space/api/v1/user/6a8411d2e717820ab7be12a5" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Jane D.", "status": "Inactive" }'
```

Allowed fields: `name`, `title`, `phone`, `status`, `email`. All are optional. Unknown fields are rejected with `422`.

---

### Delete a user

`DELETE /user/{user_id}`

```
curl -X DELETE "https://api.accessibilityondemand.space/api/v1/user/6a8411d2e717820ab7be12a5" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx"
```

<!-- TODO: say what happens to the user's files, batches and credits -->

---

### Assign or take back credits

`POST /credit/assign`

Moves credits between **your tenant** (the tenant the master key belongs to) and one of its **child tenants**.

| `action` | What happens |
|---|---|
| `ASSIGN` | `amount` credits move **from your tenant to the child tenant** |
| `UNASSIGN` | `amount` credits move **from the child tenant back to your tenant** |

> **Scope:** `to_tenant_id` must be one of your **child tenants**. You can't move credits to your own tenant or to a tenant outside your hierarchy. <!-- TODO: confirm exact enum values for action -->

**Request: assign credits to a child**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/credit/assign" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "to_tenant_id": "6a100cfc6688d9dccece50a7",
    "amount": 100,
    "action": "ASSIGN"
  }'
```

**Request: take credits back from a child**

```
curl -X POST "https://api.accessibilityondemand.space/api/v1/credit/assign" \
  -H "Authorization: Bearer aod-tmk-xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "to_tenant_id": "6a100cfc6688d9dccece50a7",
    "amount": 50,
    "action": "UNASSIGN"
  }'
```

**Fields**

| Field | Required | Meaning |
|---|---|---|
| `to_tenant_id` | yes | The child tenant's 24-character ID. It is the child in both directions, the one that receives credits on `ASSIGN` and gives them back on `UNASSIGN` |
| `amount` | yes | Whole number of credits, 1 or more |
| `action` | yes | `ASSIGN` or `UNASSIGN` |

**Response** <!-- TODO: paste a real response, and say whether it returns the new balances -->

**Errors**

| Status | When |
|---|---|
| 400 | `to_tenant_id` is your own tenant: "You can't move credits to your own tenant. Set `to_tenant_id` to the ID of one of your child tenants." |
| 400 | Unsupported `action` |
| 402 | Not enough credits: your tenant has fewer than `amount` (on `ASSIGN`), or the child has fewer than `amount` (on `UNASSIGN`) <!-- TODO: confirm --> |
| 403 | `to_tenant_id` isn't one of your child tenants |
| 422 | `amount` is 0 or negative, a field is missing, or `to_tenant_id` is malformed |

> **If a request times out, check the balances before you retry.** The transfer may already have been applied, and sending it again would move the credits twice. <!-- TODO: remove this note if the API accepts an idempotency key -->

---

## Errors specific to master keys

**Reseller master key without `tenant_id` on a file endpoint: `403 Forbidden`**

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

**Tenant is not a child of the master key's tenant: `403 Forbidden`**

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
| Reseller key without `tenant_id` on a file endpoint | 403 | Reseller accounts can't process files for their own tenant... |
| Tenant isn't your child | 403 | Tenant is not accessible with this master key |
| Parent can't act for child tenants | 403 | This tenant is not allowed to act on behalf of child tenants |
| Child hasn't allowed processing on its behalf | 403 | Child tenant has not allowed processing on its behalf |
| Child has no active Super Admin | 403 | No super admin configured for this tenant |
| Processing level not enabled | 403 | Processing level N is not enabled for this account |
| Creating a user in a Reseller tenant | 403 | Reseller accounts can't create users. Users can only be created under a customer tenant. |
| Creating a tenant with the same role without permission | 403 | You are not allowed to add <ROLE> |
| `tenant_id` used with a normal user key | 403 | tenant_id is only allowed with a tenant master key |
| Moving credits to your own tenant | 400 | You can't move credits to your own tenant. Set `to_tenant_id` to the ID of one of your child tenants. |
| Not enough credits for a transfer | 402 | <!-- TODO: exact message --> |
| Duplicate user email | 409 | A user with this email already exists |
| Malformed `tenant_id` | 422 | Request validation failed (`tenant_id`) |
| Invalid or replaced master key | 401 | Invalid tenant master key |

---

## Master key FAQ

**Q: What is a tenant master key?**
> A key starting with `aod-tmk-` that belongs to a tenant. It lets a parent tenant act for its child tenants. See [Using a tenant master key](#using-a-tenant-master-key).

**Q: What can a Reseller master key and a Customer master key do?**
> Both can create Users and Admins in their child tenants. A Customer key can also process files for its own tenant. A Reseller key can't process files for its own tenant, and a Reseller key can also create tenants.

**Q: My Reseller key says I must provide a child tenant. Why?**
> Reseller accounts can't process files for their own tenant. Add the child's `tenant_id` to the request.

**Q: Can a Reseller master key create users and admins?**
> Yes, in its **child tenants**. Set `tenant_id` to the child's ID. It can't create users in a Reseller tenant, including its own.

**Q: Whose credits are used when I act for a child?**
> The child tenant's credits. <!-- TODO: confirm -->

**Q: How do I take credits back from a child tenant?**
> Call `POST /credit/assign` with `"action": "UNASSIGN"`. The credits move from the child back to your tenant. See [Assign or take back credits](#assign-or-take-back-credits).

**Q: My credit transfer timed out. Can I send it again?**
> Check both balances first. The transfer may already have been applied, and sending it again would move the credits twice.

**Q: I generated a new master key and my old one stopped working.**
> Generating a new key replaces the old one immediately. Update every application that used the old key.

**Q: I get "Tenant is not accessible with this master key".**
> The `tenant_id` isn't a child of the master key's tenant. Check the ID.

**Q: I get "This tenant is not allowed to act on behalf of child tenants".**
> AOD hasn't granted your tenant the permission to act for its children. Contact AOD to have it enabled.

**Q: I get "Child tenant has not allowed processing on its behalf".**
> The child tenant has turned this permission off. Ask the child tenant's admin to enable it.

**Q: I can't find a file I uploaded for a child.**
> Pass the same `tenant_id` you used for the upload on every later call for that file.

[⬆ Back to the API documentation](../readme.md)

---



