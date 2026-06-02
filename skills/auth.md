# Authentication Testing

Test authentication mechanisms, session management, and token handling.

## JWT Attacks

### Detection
Pull proxy history, grep for `Authorization: Bearer eyJ` or JWT in cookies.

Decode with `base64_decode` (JWT is base64url → convert `-` to `+`, `_` to `/`, add padding).

### alg: none
```
Header:  {"alg":"none","typ":"JWT"}
Payload: {"user":"admin"}
Signature: (empty)
```
Send modified JWT: `eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJ1c2VyIjoiYWRtaW4ifQ.`

### HMAC Key Confusion
If public key is available (jwks.json), convert RSA public key to HMAC secret:
1. Get public key from JWKS endpoint
2. Use `alg: HS256` with public key as secret
3. Sign modified JWT

### kid Injection
If JWT header has `kid` (Key ID):
- Path traversal: `"kid":"../../../../../etc/passwd"`
- SQL injection: `"kid":"x' UNION SELECT 'secret'--"`
- Command injection: `"kid":"x';id;//"`

Test with `send_http1_request`, monitor for errors, privilege escalation.

## Session Attacks

### Session Fixation
1. Get a fresh session token (unauthenticated)
2. Send login request with `cookie: SESSION=PRESET_TOKEN`
3. Access authenticated endpoints with that token

### Session Prediction
Collect ~10 session tokens. Analyze via `generate_random_string` comparison:
- Check for incrementing patterns
- Check for time-based encoding
- Check for predictable components

### Logout Bypass
1. Log out → capture logout request
2. Note the session token
3. Reuse old token on authenticated endpoint

## OAuth 2.0 / OpenID

### Common Issues
- `redirect_uri` open redirect: change to attacker domain
- Missing `state` parameter → CSRF on OAuth flow
- Implicit flow token in URL fragment → token leak via Referer
- `response_type=code token id_token` → token in URL

### Test redirect_uri
Send via `send_http1_request`:
```
GET /oauth/authorize?client_id=CLIENT&redirect_uri=https://attacker.com/callback&response_type=code
```
If redirects to attacker.com with `?code=`, it's vulnerable.

## Password Reset

### Token Enumeration
- Send reset for known email → note response time/message
- Send reset for unknown email → compare
- If responses differ, email enumeration confirmed

### Token Weakness
- Collect reset tokens across multiple requests
- Check for patterns: timestamp-based, short, predictable
- Reuse old token after password change

### Host Header Poisoning
Send reset with modified Host header:
```
POST /forgot-password
Host: attacker.com
...
```
If reset link uses attacker.com domain, critical finding.

## Brute Force

Use `send_to_intruder` for credential testing:
1. Capture login request
2. Send to Intruder
3. Set payload positions on username/password
4. Use `send_to_intruder` with wordlist positions

Monitor for:
- Account lockout after N attempts
- Rate limiting (429 responses)
- Different error messages (valid vs invalid user)

## MFA Bypass

### Response Manipulation
- Complete first factor → capture success response
- Skip second factor → modify response to match success
- Check if `mfa_required: true` can be changed to `false`

### Direct Page Access
After first factor, directly access:
```
GET /dashboard
GET /settings
GET /admin
```
without completing MFA.

### CSRF on MFA Setup
During MFA enrollment, check for CSRF token in setup request. If missing, attacker can bind their own MFA to victim account.
