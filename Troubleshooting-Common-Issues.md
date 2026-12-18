# Troubleshooting Common Issues

Solutions to common problems when configuring and using the OpenID Connect Generic plugin.

**For WordPress Administrators:** This guide helps you diagnose and fix authentication issues, configuration problems, and integration challenges.

---

## Table of Contents

- [Activation Errors](#activation-errors)
- [Authentication Failures](#authentication-failures)
- [Token Validation Errors](#token-validation-errors)
- [User Creation Issues](#user-creation-issues)
- [SSL Certificate Problems](#ssl-certificate-problems)
- [Login Button Not Appearing](#login-button-not-appearing)
- [Redirect Issues](#redirect-issues)
- [Session and Token Problems](#session-and-token-problems)
- [Logging and Debugging](#logging-and-debugging)

---

## Activation Errors

### "OpenID Connect Generic is not running because its dependencies are missing"

**Symptoms:** An admin notice with this message, and no login button. Before 3.12.0, activation failed instead with a fatal error like `require_once(.../openid-connect-generic/vendor/autoload.php): failed to open stream: No such file or directory`.

**Cause:** The plugin was installed from the GitHub source code (the repository or its "Download ZIP" button), which doesn't include the `vendor/` folder. With a Packagist install, the site isn't loading the project's `vendor/autoload.php`.

**Solution:**
- Install the plugin from [WordPress.org](https://wordpress.org/plugins/daggerhart-openid-connect-generic/) (**Plugins > Add New**), which includes everything it needs.
- Or, to run it from source, run `composer install --no-dev` in the plugin folder, then activate it. See [[Installing from Source|Home#installing-from-source]].
- For a Packagist install, load the project's `vendor/autoload.php` in `wp-config.php` (Bedrock does this already). See [[Installing with Composer|Home#installing-with-composer]].

---

## Authentication Failures

### "Authentication Failure: User not found in identity provider"

**Cause:** The IDP did not return user information.

**Solutions:**
1. **Check scope configuration:**
   - Ensure `openid` scope is included (required)
   - Add `email` and `profile` scopes
   - Settings > OpenID Connect Client > OpenID Scope

2. **Verify IDP permissions:**
   - Check that your IDP app has permission to read user data
   - Ensure required claims are configured in IDP

3. **Test userinfo endpoint:**
   - Verify Userinfo Endpoint URL is correct
   - Test endpoint manually with a valid access token

---

### "Authentication Failure: Existing user account already exists"

**Cause:** A WordPress user with the same email/username exists but isn't linked to IDP account.

**Solutions:**
1. **Enable Link Existing Users:**
   - Settings > OpenID Connect Client > User Settings
   - Check "Link Existing Users"
   - This automatically links matching accounts

2. **Manually link accounts:**
   - Use a plugin hook to link accounts programmatically
   - See [[Hooks & Filters Reference|Hooks-and-Filters-Reference]]

3. **Change user identity method:**
   - Try different Identity Key value
   - Settings > OpenID Connect Client > Identity Key
   - Try: `sub`, `email`, or `preferred_username`

---

### "Your login could not be linked to an existing account"

**Cause:** Since 3.11.4, Link Existing Users only links an account when the IDP confirms the email address is verified. Since 3.11.7, the email address or user name from the IDP must also be the same as the one on the WordPress account. With [[Enable Logging|Settings-Reference#enable-logging]] on, the log shows which check failed:

- `link-user-mismatch`: the email address (or user name, with Identify with User Name) from the IDP is not the same as the one stored on the matching WordPress account. Only letter case may differ. An accented letter, as in `josé` and `jose`, is a difference.
- `link-email-not-verified`: the IDP says the email address is not verified. Verify it at the IDP.
- `link-requires-verified-email`: the IDP doesn't send `email_verified` (for example, Microsoft Entra ID), you link by user name, or [[Email Formatting|Settings-Reference#email-formatting]] builds an address that is not the IDP's `email` claim.
- `link-identity-mismatch`: the WordPress account is already linked to a different IDP identity. Since 3.11.6, an existing link is never replaced, even when the email is verified. Since 3.11.7 the stored identity must be exactly what the IDP sends, so this also happens when the IDP sends a `sub` that differs only by letter case or accents. The log then also has the line "No user has exactly this subject identity".

**Solutions:**
1. **Require verified email at the IDP** so it sends `email_verified: true`
2. **For `link-user-mismatch`:** correct the email address or user name on the WordPress account so it is the same as the IDP's. With Identify with User Name, an email-style IDP name such as `jane@example.com` is compared by the part before the `@`, so it matches the WordPress user name `jane`
3. **For `link-requires-verified-email`:** if your IDP stops people from using an email address or user name that belongs to someone else, check [[Link Users Without Verified Email|Settings-Reference#link-users-without-verified-email]]
4. **For `link-identity-mismatch`:** remove the old link by deleting the user's `openid-connect-generic-subject-identity` user meta, then log in again. When moving to a new IDP where every user's `sub` changes, clear the links first: `wp user meta delete <user-id> openid-connect-generic-subject-identity`

---

### "Invalid state" or "Missing state"

**Cause:** The login state is missing, expired, already used, or was started in a different browser. Since 3.11.4 the state is tied to the browser that started the login with a cookie, named `wordpress_openid_connect_generic_browser` since 3.11.6 (`wp-openid_connect_generic_browser` in 3.11.5, `openid-connect-generic-browser` in 3.11.4).

**Find the cause:** enable logging (Settings > OpenID Connect Client > Enable Logging), try the login again, and look for a log entry of type `invalid-state` (3.11.5 and later). It says which check failed:
- "State not found or expired." - see solutions 1, 2 and 4
- "Browser cookie missing from the request." - see solution 3
- "Browser cookie does not match the state." or "State is not linked to a browser." - the login was finished in a different browser, or the login page was served from a cache

**Solutions:**
1. **Increase state time limit:**
   - Settings > OpenID Connect Client > State Time Limit
   - Default: 180 seconds (3 minutes)
   - Try: 300-600 seconds (5-10 minutes)

2. **Check for caching interference:**
   - Object caching (Redis, Memcached) may be flushing transients too aggressively
   - Add exception for `openid-connect-generic-state--*` transients
   - Page caching must not cache `wp-login.php` (including `?openid-connect-generic-start=` URLs) or the callback URL

3. **Cookie blocked or login finished in another browser:**
   - The login cookie must reach the callback URL. Managed hosts such as WP Engine and Pantheon only pass cookies with WordPress-style names to PHP. 3.11.4 used a name they strip, and WP Engine also strips the 3.11.5 name on the Alternate Redirect URI callback (`/openid-connect-authorize`), so update to 3.11.6 or later.
   - If you added the `openid-connect-generic-browser-cookie-name` filter as a workaround on 3.11.5, you can remove it after updating to 3.11.6.
   - If a proxy, CDN or host still strips the cookie, change its name with the [[openid-connect-generic-browser-cookie-name|Hooks-and-Filters-Reference#openid-connect-generic-browser-cookie-name]] filter.
   - Users must finish the login in the browser they started it in. Copying a login URL into a different browser fails.

4. **Browser taking too long:**
   - Users may be sitting on IDP login page too long
   - Educate users to complete login promptly

5. **Clock synchronization:**
   - Ensure server time is accurate (NTP)
   - Time skew can cause state expiration issues

---

## Token Validation Errors

### "Token validation failed: Invalid issuer"

**Cause:** The `iss` (issuer) claim in the token doesn't match expected value.

**Solutions:**
1. **Check issuer configuration:**
   - Settings > OpenID Connect Client > Issuer
   - Leave blank to auto-derive from Login Endpoint URL
   - Or set explicitly to match IDP's issuer claim

2. **Verify IDP issuer value:**
   - Check IDP's `.well-known/openid-configuration`
   - Look for `"issuer"` field
   - Copy exact value to plugin's Issuer setting

3. **Common issuer patterns:**
   ```
   Azure AD: https://login.microsoftonline.com/{tenant-id}/v2.0
   Entra ID multitenant: https://login.microsoftonline.com/{tenantid}/v2.0
   Google: https://accounts.google.com
   Keycloak: https://keycloak.example.com/realms/{realm-name}
   ```

---

### "Token validation failed: JWT signature verification failed"

**Cause:** Token signature cannot be verified using IDP's public keys.

**Solutions:**
1. **Configure JWKS URI:**
   - Settings > OpenID Connect Client > JWKS URI
   - Find endpoint in IDP's `.well-known/openid-configuration`
   - Usually: `https://your-idp.com/.well-known/jwks.json`

2. **Clear JWKS cache:**
   - Keys may be cached and outdated. Since 3.12.1 the plugin fetches them again when a token uses a key it hasn't cached
   - To clear the cache, delete the `openid_connect_generic_jwks_*` option (before 3.12.1: the `openid_connect_jwks_*` transient):
     ```
     wp option list --search='openid_connect_generic_jwks_*' --field=option_name
     wp option delete <option name>
     ```

3. **Verify JWKS endpoint accessibility:**
   - Test URL in browser - should return JSON with keys
   - Ensure WordPress server can reach the URL
   - Check firewall and network restrictions

4. **Check Allow Internal IDP setting:**
   - If JWKS endpoint is on internal network
   - Enable "Allow Internal IDP" setting
   - Settings > OpenID Connect Client > Allow Internal IDP

---

### "JWKS endpoint returned HTTP …" or "Failed to fetch JWKS from identity provider"

**Cause:** The plugin couldn't fetch the IDP's signing keys from the JWKS URI, and has no keys from an earlier fetch to fall back on. While it waits to retry, the log shows "JWKS unavailable, next retry at …".

**Solutions:**
1. **Read the log entry:** with logging enabled, a failed fetch logs the HTTP status, the `Content-Type`, `Retry-After` and `Cache-Control` headers, and the start of the response. A `403` page often says why the server refused the request (some IDPs, such as Google, block some hosting providers' IP addresses).
2. **Fix the cause, then save the plugin settings:** after a failure the plugin waits before fetching again (1 minute while no keys are stored, longer when it can fall back on stored keys). Saving the settings lets the next login fetch at once.
3. **Check the URL and network access** as for [JWT signature verification failed](#token-validation-failed-jwt-signature-verification-failed).

---

### "JWT verification failed: Provided key is too short"

**Cause:** The IDP signs tokens with an RSA key shorter than 2048 bits. Since 3.12.1 these are rejected.

**Solution:** Configure the IDP to sign with an RSA key of 2048 bits or more, then log in again.

---

### "Token validation failed: Invalid audience"

**Cause:** The `aud` (audience) claim doesn't match Client ID.

**Solutions:**
1. **Verify Client ID:**
   - Settings > OpenID Connect Client > Client ID
   - Must exactly match Client ID configured in IDP
   - Case-sensitive, no extra spaces

2. **Check IDP configuration:**
   - Ensure Client ID in IDP matches WordPress setting
   - Some IDPs use different audience values - check documentation

---

## User Creation Issues

### "User creation failed: Email already exists"

**Cause:** Email address is already used by another WordPress user.

**Solutions:**
1. **Enable Link Existing Users:**
   - Settings > OpenID Connect Client > User Settings
   - Check "Link Existing Users"

2. **Change identity method:**
   - Settings > OpenID Connect Client > Identify with User Name
   - Check this to use username instead of email for matching

3. **Customize email formatting:**
   - Settings > OpenID Connect Client > Email Formatting
   - Use template to create unique emails: `{sub}@company.local`

---

### "New users not being created"

**Cause:** User creation is disabled or blocked by filter.

**Solutions:**
1. **Enable user creation:**
   - Settings > OpenID Connect Client > User Settings
   - Check "Create user if does not exist"

2. **Check filters:**
   - Look for `openid-connect-generic-user-creation-test` filter in your theme/plugins
   - This filter can block user creation
   - Comment out or adjust filter logic

3. **Review PHP error logs:**
   - User creation may be failing due to PHP errors
   - Check WordPress debug.log
   - Enable WP_DEBUG to see errors

---

### "Users created with wrong role"

**Cause:** WordPress assigns Subscriber role by default.

**Solutions:**
1. **Use user creation hook:**
   ```php
   add_action('openid-connect-generic-user-create', function($user, $user_claim) {
       // Assign role based on IDP claim
       if (!empty($user_claim['role'])) {
           $user->set_role($user_claim['role']);
       }
   }, 10, 2);
   ```

2. **Use update user hook:**
   ```php
   add_action('openid-connect-generic-update-user-using-current-claim', function($user, $user_claim) {
       // Update role on every login
       if (!empty($user_claim['groups']) && in_array('admins', $user_claim['groups'])) {
           $user->set_role('administrator');
       }
   }, 10, 2);
   ```

3. **See code examples:**
   - [[Hooks & Filters Reference|Hooks-and-Filters-Reference]]
   - [[Code Examples by Use Case|Code-Examples-By-Use-Case]]

---

## SSL Certificate Problems

### "SSL certificate problem: unable to get local issuer certificate"

**Cause:** WordPress cannot verify IDP's SSL certificate.

**Solutions:**
1. **Fix SSL certificates (production):**
   - **Do not disable SSL verification in production**
   - Install proper SSL certificates on IDP
   - Or add IDP's CA certificate to server's trusted store

2. **Development only - Disable SSL Verify:**
   - Settings > OpenID Connect Client > Disable SSL Verify
   - **Only works with:** `WP_DEBUG=true` and `WP_ENVIRONMENT_TYPE=local`
   - **Automatically disabled in production**

3. **Update CA certificates:**
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install ca-certificates
   sudo update-ca-certificates

   # CentOS/RHEL
   sudo yum update ca-certificates
   ```

---

### "Cannot connect to internal IDP (localhost, 192.168.x.x)"

**Cause:** SSRF protection blocks requests to internal/private networks.

**Solutions:**
1. **Enable Allow Internal IDP:**
   - Settings > OpenID Connect Client > Allow Internal IDP
   - **Security warning:** Only enable for legitimate internal IDPs

2. **Use public URLs:**
   - If possible, use public URLs even for development
   - Use ngrok or similar tools to expose local IDP

---

## Login Button Not Appearing

### "OpenID Connect button doesn't show on login page"

**Cause:** Login Type is set to Auto Login, or theme/plugin conflict.

**Solutions:**
1. **Check Login Type:**
   - Settings > OpenID Connect Client > Login Type
   - Change from "Auto Login" to "OpenID Connect button"

2. **Test with default theme:**
   - Switch to Twenty Twenty-Four or another default theme
   - If button appears, your theme has a custom login page

3. **Check for login page customization:**
   - Some plugins (WooCommerce, custom login plugins) replace wp-login.php
   - Use shortcode instead: `[openid_connect_generic_login_button]`
   - See [[Shortcodes]] for details

---

## Redirect Issues

### "Stuck in redirect loop after login"

**Cause:** Redirect URL misconfiguration or conflict.

**Solutions:**
1. **Try Alternate Redirect URI:**
   - Settings > OpenID Connect Client > Alternate Redirect URI
   - Check the box
   - **Important:** Visit Settings > Permalinks and click Save (flush rewrites)

2. **Update IDP redirect URI:**
   - Get correct redirect URI from Settings > OpenID Connect Client (shown at top)
   - Update in your IDP application configuration

3. **Check Enforce Privacy:**
   - Settings > OpenID Connect Client > Enforce Privacy
   - If enabled, may cause loops with certain plugins

4. **Disable conflicting plugins:**
   - Temporarily disable caching plugins
   - Disable security plugins that might interfere

---

### "Returns to wrong page after login"

**Cause:** Redirect settings or WordPress defaults.

**Solutions:**
1. **Enable Redirect Back to Origin:**
   - Settings > OpenID Connect Client > Redirect Back to Origin Page
   - Users return to page where they clicked login

2. **Use redirect hook:**
   ```php
   add_action('openid-connect-generic-redirect-user-back', function($redirect_url, $user) {
       // Custom redirect logic
       if ($user->has_cap('edit_posts')) {
           wp_redirect(admin_url('edit.php'));
           exit;
       }
   }, 10, 2);
   ```

---

## Session and Token Problems

### "Users getting logged out unexpectedly"

**Cause:** Token expiration or session management issues.

**Solutions:**
1. **Check token refresh (since 3.12.0):**
   - With Token Refresh Enable on (the default), users are logged out when their access token expires and the IDP rejects the refresh
   - Enable logging and look for `request_new_tokens` entries followed by an error
   - IDPs that don't send a new refresh token with each refresh (such as Google, Salesforce and AWS Cognito) logged users out at the second refresh before 3.12.1. Update the plugin
   - If your IDP rejects refresh requests, fix its refresh token settings or turn off Token Refresh Enable. See [[Token Refresh Enable|Settings-Reference#token-refresh-enable]]

2. **Check WordPress session settings:**
   - WordPress sessions are separate from IDP tokens
   - Default: 2 days (can be extended with plugins)

3. **Disable Redirect on Logout:**
   - Settings > OpenID Connect Client > Redirect on Logout
   - Uncheck if users are being logged out too aggressively

---

## Logging and Debugging

### Enabling Debug Logging

**1. Enable plugin logging:**
- Settings > OpenID Connect Client > Log Settings
- Check "Enable Logging"
- Set Log Limit (default 1000)
- View logs at bottom of settings page

**2. Enable WordPress debugging:**
```php
// Add to wp-config.php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

**3. Check debug.log:**
```bash
tail -f wp-content/debug.log
```

---

### Understanding Log Messages

**Common log entries:**

- **"Authentication request started"** - User clicked login button
- **"Retrieved authentication token"** - Got token from IDP
- **"Retrieved user claim"** - Got user information from IDP
- **"Existing user found"** - Matched to WordPress user
- **"New user created"** - Created new WordPress account
- **"User logged in"** - Authentication complete

**Error indicators:**
- "Token validation failed"
- "User creation failed"
- "Authentication failure"

---

### Testing Endpoints Manually

**Test IDP's discovery document:**
```bash
curl https://your-idp.com/.well-known/openid-configuration
```

Should return JSON with all endpoints.

**Test JWKS endpoint:**
```bash
curl https://your-idp.com/.well-known/jwks.json
```

Should return JSON with public keys.

---

### Bypassing Auto-Login

If Auto-Login (SSO) is enabled and you need to access WordPress admin:

**Method 1: Direct admin URL with parameter:**
```
https://yoursite.com/wp-?oidc_auto_login=0
```

**Method 2: Define bypass constant:**
```php
// Add to wp-config.php temporarily
define('OIDC_AUTO_LOGIN_BYPASS', true);
```

**Method 3: Database access:**
- Update `wp_options` table
- Find `openid_connect_generic_settings` option
- Change `login_type` from `auto` to `button`

---

## Getting Help

### Before Opening an Issue

1. ✅ Enable logging and review logs
2. ✅ Check this troubleshooting guide
3. ✅ Review [[FAQ]]
4. ✅ Test with default theme and no other plugins
5. ✅ Check WordPress and PHP error logs

### Opening a GitHub Issue

Include:
- WordPress version
- PHP version
- Plugin version
- IDP type (Azure AD, Google, Keycloak, etc.)
- Relevant log entries (redact secrets!)
- Steps to reproduce
- Expected vs actual behavior

**[Report Issue on GitHub](https://github.com/oidc-wp/openid-connect-generic/issues)**


