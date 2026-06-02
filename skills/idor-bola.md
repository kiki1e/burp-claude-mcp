# IDOR / BOLA Testing

Test for Insecure Direct Object Reference and Broken Object Level Authorization.

## Detection Workflow

### Step 1: Identify Object References
Use `get_proxy_http_history_regex` with patterns:
```
id=|uid=|user_id=|userId=|account=|profile=|order=
document=|file=|resource=|note=|comment=|post=
```

### Step 2: Collect Object IDs
From proxy history, extract all numeric IDs and GUIDs. Note:
- Which user session each ID belongs to
- Response patterns (200=accessible, 302/403=protected)
- Parameter location (URL path, query, body, header)

### Step 3: Test ID Manipulation

#### Numeric IDs
Send modified requests via `send_http1_request`:
- Increment: `id=100` → `id=101`, `id=102`
- Decrement: `id=100` → `id=99`, `id=98`
- Boundary: `id=0`, `id=-1`, `id=999999`
- Negative: `id=-100`
- Array: `id[]=100&id[]=101`

#### GUID/UUID
- Swap GUID between two user sessions
- Test with empty: `id=`
- Test with null: `id=null`, `id=00000000-0000-0000-0000-000000000000`

#### Predictable IDs
- Encode/decode with `base64_decode`: `id=eyJ1c2VyIjoxMDB9Cg==` → modify → `base64_encode`
- Hash-based: `id=md5(100)` → try `id=md5(101)`

### Step 4: Compare Responses
Send original and modified request. Compare:
- HTTP status (200 vs 403)
- Content-Length difference (>10% = different data)
- Response body diff (new user data = confirmed IDOR)
- Response headers (Set-Cookie for different user)

### Step 5: Test Unauthenticated
Remove auth headers and retry. If the endpoint works without auth, it's a critical finding.

## Common IDOR Locations

- **User profiles**: `GET /api/users/1234`
- **Orders**: `GET /api/orders/5678`
- **Invoices**: `GET /invoices/INV-001.pdf`
- **Messages**: `GET /api/messages/42`
- **Files**: `GET /files/abcd1234.docx`
- **Admin endpoints**: `GET /admin/users/1234` (guessed)

## Confirmation Criteria

**Confirmed IDOR**: Different response body (belongs to another user)
**Suspected IDOR**: Same status but unable to verify ownership
**False positive**: Consistent 403 or redirect to login
