---
name: php-owasp-top10
description: 'OWASP Top 10 security checklist for a PHP RESTful API. Use when: reviewing or writing PHP code for security, auditing an endpoint, checking for IDOR, SQL injection, XSS, weak hashing, session/auth flaws, SSRF, exposed config, logging gaps, or vulnerable dependencies. Triggers: "owasp", "security review", "security audit", "check for vulnerabilities", "is this secure", "sql injection", "xss", "idor", "ssrf", "broken access control", "security checker", "composer audit".'
---

# PHP OWASP Top 10

Security checklist applied to a PHP RESTful API. Applies to any PHP version and framework.

## Before Running

Ask the user using the `vscode_askQuestions` tool:

1. Ask for the **PHP version** and the **framework name with its version** (ex: Laravel 10, Symfony 6). Do not assume them from the workspace.
2. List the 10 verification options (A01 to A10) and ask **which one(s)** to run. Running all 10 is not always needed — run only the selected items.

| Code | Verification |
|------|--------------|
| A01 | Broken Access Control / IDOR |
| A02 | Cryptographic Failures |
| A03 | Injection (SQL, Command) |
| A04 | Insecure Design |
| A05 | Security Misconfiguration |
| A06 | Vulnerable and Outdated Components |
| A07 | Identification and Authentication Failures |
| A08 | Software and Data Integrity Failures |
| A09 | Security Logging and Monitoring Failures |
| A10 | Server-Side Request Forgery (SSRF) |

## Core Principles

1. **Validate All Input** — never trust `$_GET`, `$_POST`, or `$_COOKIE`. Use strict validation (`filter_var` with specific filters, regex) and reject anything not matching the expected format.
2. **Use Prepared Statements** — always use PDO or the query builder with parameter binding. Never concatenate variables into SQL strings.
3. **Escape Output** — use `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')` when rendering user data in HTML. Match escaping to context (HTML, JS, URL).
4. **Enforce Least Privilege** — run PHP with the lowest permissions and disable dangerous functions (`exec`, `shell_exec`, `eval`) via `disable_functions` when not needed.
5. **Keep Dependencies Updated** — keep PHP, Composer packages and the framework patched.

## A01 — Broken Access Control

- Users can only act on or access resources inside their authorized scope.
- Check endpoints for IDOR: an object ID from the request must be constrained by the authenticated user.
- Prefer UUIDs as object identifiers.

```php
$sth = $dbh->prepare("SELECT * FROM orders WHERE order_id = ? AND user_id = ?");
$sth->execute([$orderId, $userId]);
```

## A02 — Cryptographic Failures

- Hash passwords with `password_hash` and verify with `password_verify`.
- Use strong algorithms: bcrypt, or sha256 with salt.
- Store all passwords and secret tokens hashed.
- Nginx must serve over HTTPS with SSL.

```php
$stored_hash = password_hash($_POST['password'], PASSWORD_BCRYPT, ['cost' => 13]);

if (password_verify($_POST['password'], $stored_hash)) {
    echo 'Password is valid!';
}
```

## A03 — Injection (SQL, Command)

- Always use prepared statements; never bind input strings into the query text.
- Sanitize user input before storing.

```php
$sth = $dbh->prepare("SELECT * FROM users WHERE email = ? AND password = ?");
$sth->execute([$email, $password]);
```

## A04 — Insecure Design

- Rate limit login attempts to 5.
- Tokens must be cryptographically random and at least 128 bits.
- Sensitive operations (email change, payment) must require the user to authenticate again.

```php
$token = bin2hex(random_bytes(32));
$expireDate = (new \DateTime())->format('Y-m-d');
$sth = $dbh->prepare("INSERT INTO password_resets (email, token, expirer_date) VALUES (?, ?, ?)");
$sth->execute([$emailLogged, $token, $expireDate]);
```

## A05 — Security Misconfiguration

- Do not expose error messages or the PHP version.
- Verify configuration files and directories are not exposed: `.env`, `composer.json`, `/config/`, `/logs/`.

```conf
display_errors = Off
display_startup_errors = Off
log_errors = On
error_log = /var/logs/php_errors.logs
expose_php = Off
error_reporting = E_ALL
```

```bash
apt search gobuster
composer audit
composer require enlightn/security-checker -n

find vendor/* -type f -regex ".*securi.*"
php vendor/bin/security-checker security:check composer.lock
```

## A06 — Vulnerable and Outdated Components

- Use `composer audit` to list CVEs in installed packages.

```bash
which composer
rm -f /usr/bin/composer
mv composer.phar /usr/local/bin/composer
composer audit -n
```

## A07 — Identification and Authentication Failures

- Always regenerate the session ID.
- Set session expiration, `httponly` and `sameSite` strict.

```php
session_regenerate_id(true);
$_SESSION['user_id'] = $user['id'];
$_SESSION['created_at'] = time();

session_set_cookie_params([
    'lifetime' => 300,
    'path' => '/',
    'domain' => $_SERVER['HTTP_HOST'],
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
]);
```

## A08 — Software and Data Integrity Failures

- Validate all data integrity.
- Never store or load PHP classes from session cookies.
- Use `unserialize` only with `allowed_classes => false`.

```php
$user_prefs = [];
$prefs_json = json_encode($user_prefs);
$prefs_array = json_decode($prefs_json, true);
$obj = unserialize('', ['allowed_classes' => false]);
```

## A09 — Security Logging and Monitoring Failures

- Log IP address, HTTP user agent, payload and date.
- Log the user ID when available.
- Store logs outside the webroot, unreachable over HTTP.
- Log in JSON format for tool compatibility.

```php
function logError(): void
{
    $tableModel->create([
        'ip' => $_SERVER['REMOTE_ADDR'] ?? 'unknown',
        'http_agent' => $_SERVER['HTTP_USER_AGENT'] ?? 'unknown',
        'payload' => request->all()->toJson(),
        'date' => now()->format('Y-m-d H:i:s'),
    ]);
}
```

## A10 — Server-Side Request Forgery (SSRF)

Do not pass user-supplied URLs directly to HTTP clients such as `file_get_contents()` or `curl_exec()`. `FILTER_VALIDATE_URL` is not a security control; it allows `file://` and `php://`.

Use a strict allowlist of permitted hosts and schemes. If arbitrary URLs are required, resolve the hostname, block private IP ranges (RFC1918, loopback, link-local), disable redirects and pin the resolved IP to prevent DNS rebinding.

```php
function safeFetch(string $userUrl): string
{
    $parsed = parse_url($userUrl);
    if (!$parsed || !in_array(strtolower($parsed['scheme'] ?? ''), ['http', 'https'])) {
        throw new InvalidArgumentException('Only HTTP/HTTPS allowed.');
    }

    $allowedHosts = ['api.trusted.com', 'cdn.example.com'];
    if (!in_array($parsed['host'] ?? '', $allowedHosts, true)) {
        throw new RuntimeException('Host not permitted.');
    }

    $safeUrl = 'https://' . $parsed['host'] . ($parsed['path'] ?? '/');

    $ch = curl_init($safeUrl);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_FOLLOWLOCATION, false);
    curl_setopt($ch, CURLOPT_TIMEOUT, 5);
    $response = curl_exec($ch);
    curl_close($ch);

    return $response ?: '';
}
```

## Review Procedure

1. Identify user-controlled inputs and validate each one.
2. Check every query for parameter binding.
3. Check object access for IDOR and missing ownership constraints.
4. Verify hashing, token generation and session handling.
5. Check config exposure and error output.
6. Run `composer audit` for vulnerable dependencies.
7. Verify SSRF protections on any outgoing request built from input.
8. Confirm logging captures IP, agent, payload, date and user ID.
