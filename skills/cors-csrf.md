# CORS & CSRF Testing

Test for Cross-Origin Resource Sharing misconfigurations and Cross-Site Request Forgery.

## CORS Testing

### Step 1: Identify CORS Headers
Use `get_proxy_http_history_regex`:
```
Access-Control-Allow-Origin
Access-Control-Allow-Credentials
```

### Step 2: Origin Reflection Test
Send via `send_http1_request` with different Origin headers:

| Origin | Expected Behavior |
|--------|-------------------|
| `https://evil.com` | NOT reflected (safe) |
| `https://target.com.evil.com` | NOT reflected (safe) |
| `null` | Should not be allowed with credentials |
| `https://target.com` | Reflected (normal for same-origin) |
| `http://target.com` | Check HTTPS→HTTP |

Use `create_repeater_tab` to iterate through origins.

### Step 3: Credential Test
If origin is reflected AND `Access-Control-Allow-Credentials: true`:
- Any origin can read authenticated responses = **critical CORS misconfig**

### Step 4: Null Origin Test
```http
GET /api/user/data HTTP/1.1
Origin: null
```
Sandboxed iframes, data: URLs, and file: URLs send `Origin: null`. If allowed + credentials, critical.

### Step 5: Subdomain Takeover CORS
If allowed origin is `*.target.com`:
- Find unclaimed subdomain
- Claim it, host exploit page
- Victims visiting claimed subdomain can have their data read

### Step 6: Pre-Flight Bypass
Some servers only validate Origin on pre-flight:
```http
OPTIONS /api/sensitive HTTP/1.1
Origin: https://evil.com
Access-Control-Request-Method: GET
```
Check if pre-flight response allows it. If yes, actual GET may proceed without Origin check.

## CSRF Testing

### Step 1: Identify State-Changing Actions
From proxy history, find requests that:
- Create/update/delete resources
- Change passwords, emails, settings
- Transfer money, place orders
- Follow/unfollow, like/unlike

### Step 2: Check CSRF Protections
For each state-changing request, look for:
- CSRF token in body/header (`csrf`, `_csrf`, `xsrf`, `_token`)
- `SameSite` cookie attribute
- Custom headers (`X-Requested-With`, `X-CSRF-Token`)
- `Origin`/`Referer` validation

### Step 3: CSRF Token Bypass
Test with `send_http1_request`:

| Bypass | Technique |
|--------|-----------|
| Remove token | Delete CSRF parameter entirely |
| Empty token | `csrf=` |
| Static token | Fixed value like `csrf=aaa` |
| Reuse token | Use token from another session |
| Predictable | Token = base64(userid+timestamp) |
| Cookie only | CSRF token only checked in cookie, not body |

### Step 4: SameSite Bypass
| Cookie Setting | Bypassable? |
|----------------|-------------|
| `SameSite=Strict` | No |
| `SameSite=Lax` | Yes, via GET requests |
| `SameSite=None` | Yes, if Secure is also set |
| No SameSite | Yes |

For Lax bypass: use GET for state-changing actions:
```
GET /api/change-password?new=attacker123
```

### Step 5: Header Validation Bypass
If server checks `Referer` or `Origin`:
- Remove header entirely (some servers allow missing)
- Use `Referer: https://target.com.evil.com/`
- Use `Referer: https://evil.com/?https://target.com/`

### Step 6: Content-Type Bypass
If server checks Content-Type:
- `application/json` with `text/plain` (some parsers accept)
- `multipart/form-data` boundary tricks
- Empty Content-Type

## CSRF PoC Generation
When CSRF is confirmed:
1. Copy the vulnerable request from proxy history
2. Generate HTML form that auto-submits with victim's cookies
3. Test in incognito browser window
4. Document with proof-of-concept code in report
