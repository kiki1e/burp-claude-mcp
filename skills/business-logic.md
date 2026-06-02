# Business Logic Testing

Test for application logic flaws, race conditions, and workflow abuse.

## Identify Multi-Step Processes
Use `get_proxy_http_history` to trace complete user flows:
- Registration → email verification → login
- Product browse → add to cart → checkout → payment
- Password reset request → receive token → set new password
- Profile view → edit → save
- Admin: user list → edit user → save changes

## Common Patterns

### Step Skipping
1. Map all steps in a process by their request sequence
2. Try accessing later steps directly without completing earlier ones

Example: After step 1 (verify email), directly request step 3:
```
GET /checkout/confirm?order=1234
```
If page loads without completing step 2, the flow is broken.

### Parameter Manipulation
Send modified requests via `send_http1_request`:

**Price Manipulation**
```
POST /cart/checkout
price=100 → price=1
total=100 → total=-100
quantity=1 → quantity=-1
```

**Privilege Escalation via Parameters**
```
POST /api/user/update
{"name":"attacker","role":"admin"}

POST /api/user/update
{"name":"attacker","isAdmin":true}
```

**Coupon Abuse**
```
coupon=10PERCENT → apply → remove → apply again
coupon=100OFF → apply to $1 item (negative total = refund)
```

### IDOR via Bulk Operations
```
POST /api/batch-delete
{"ids":[1234]}  →  {"ids":[1234,5678,9999]}
```

### Workflow Bypass
**Payment bypass:**
- Change `payment_status=pending` to `payment_status=paid` in response
- Check if client sends `amount` parameter (modify it)

**Approval bypass:**
- `isApproved=false` → `isApproved=true`
- `status=draft` → `status=published`
- Modify response from server, not request

### Race Conditions
Use `send_to_intruder` with null payloads (concurrent mode):

**Duplicate coupon:**
```
POST /apply-coupon?code=FREEMONEY
Send 5 concurrent requests simultaneously
```

**Overdraft/negative balance:**
```
POST /transfer
amount=100
balance_check=pass → send concurrent withdrawals
```

**Race on registration:**
```
POST /register?username=admin
Send concurrent registrations with same username
```

### Negative Value Testing
| Parameter | Test Value |
|-----------|-----------|
| quantity | `-1`, `0`, `-999` |
| price | `-100`, `0`, `0.01` |
| amount | `-1000` |
| page_size | `-1` (might return all records) |
| limit | `-1`, `0` |
| offset | `-1` |

### Array & Type Juggling
| Input | Example |
|-------|---------|
| Array | `id[]=1&id[]=2` (bypass single-ID check) |
| Boolean | `id=true` (might match all records) |
| Null | `id=null` |
| Wildcard | `id=*`, `id=%` |
| JSON type | `{"id": 1}` vs `{"id": [1,2,3]}` |

## Response Analysis
- Accessing later steps succeeds → flow broken
- Modified price/quantity accepted → financial impact
- Admin role assigned → privilege escalation
- Concurrent requests succeeded → race condition
