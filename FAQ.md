# Frequently Asked Questions

Quick answers to common questions about the OpenID Connect Generic plugin.

**Related Documentation:**
- [Quick Start](Home#quick-start) - Get started in 5 minutes
- [Settings Reference](admin/Settings-Reference) - Complete settings documentation
- [Troubleshooting Common Issues](admin/Troubleshooting-Common-Issues) - Fix configuration problems
- [Hooks & Filters Reference](developer/Hooks-and-Filters-Reference) - Extend plugin behavior

---

## What is the client's Redirect URI?

Most OAuth2 servers should require a whitelist of redirect URIs for security purposes. The Redirect URI provided
by this client is like so:  `https://example.com/wp-admin/admin-ajax.php?action=openid-connect-authorize`

Replace `example.com` with your domain name and path to WordPress.

**See Also:**
- [Identity Provider Configuration](admin/Identity-Provider-Configuration) - IDP setup guidance
- [Alternate Redirect URI setting](admin/Settings-Reference#alternate-redirect-uri)

---

## Can I change the client's Redirect URI?

Some OAuth2 servers do not allow for a client redirect URI to contain a query string. The default URI provided by
this module leverages WordPress's `admin-ajax.php` endpoint as an easy way to provide a route that does not include
HTML, but this will naturally involve a query string. Fortunately, this plugin provides a setting that will make use of
an alternate redirect URI that does not include a query string.

On the settings page for this plugin (Dashboard > Settings > OpenID Connect Generic) there is a checkbox for
**Alternate Redirect URI**. When checked, the plugin will use the Redirect URI
`https://example.com/openid-connect-authorize`.

**Important:** After enabling this setting, you must flush WordPress rewrite rules by visiting Settings > Permalinks and clicking Save.

**See Also:**
- [Alternate Redirect URI setting documentation](admin/Settings-Reference#alternate-redirect-uri)
- [Redirect issues troubleshooting](admin/Troubleshooting-Common-Issues#redirect-issues)

---

## How do I configure the plugin settings?

There are two ways to configure plugin settings:

### 1. Via Admin UI (Recommended for Testing)

Go to **Dashboard > Settings > OpenID Connect Client** and fill in the required fields:
- Client ID
- Client Secret
- OpenID Scope
- Login Endpoint URL
- Userinfo Endpoint URL
- Token Validation Endpoint URL

### 2. Via PHP Constants (Recommended for Production)

Define settings in your `wp-config.php` file to lock them down and keep secrets out of the database:

```php
define('OIDC_CLIENT_ID', 'your-client-id');
define('OIDC_CLIENT_SECRET', 'your-secret');
define('OIDC_ENDPOINT_LOGIN_URL', 'https://idp.example.com/oauth2/authorize');
// ... etc
```

**See Also:**
- [Settings Reference](admin/Settings-Reference) - Complete documentation for all 31 settings
- [Environment Variables & Constants](admin/Configuration-Environment-Variables-Constants) - Lock settings via code
- [Quick Start](Home#quick-start) - 5-minute setup guide

---

## How do I find my IDP's endpoints?

Most identity providers publish their OpenID Connect endpoints at a discovery URL:

```
https://your-idp.com/.well-known/openid-configuration
```

This JSON document contains all the endpoints you need:
- `authorization_endpoint` → Login Endpoint URL
- `token_endpoint` → Token Validation Endpoint URL
- `userinfo_endpoint` → Userinfo Endpoint URL
- `jwks_uri` → JWKS URI
- `end_session_endpoint` → End Session Endpoint URL
- `issuer` → Issuer (if needed)

**See Also:**
- [Identity Provider Configuration](admin/Identity-Provider-Configuration) - Finding IDP information
- [Azure AD guide](Identity-Provider-Configuration:-Microsoft-Azure-Active-Directory(AD))
- [Google Workspace guide](Identity-Provider-Configuration:-Google-Workspace-(G-Suite-Google-Apps))
- [Keycloak guide](Identity-Provider-Configuration:-Keycloak)

---

## How do I customize the login button text?

There are two ways:

### 1. Via Settings
Go to **Dashboard > Settings > OpenID Connect Client** and find the "Login Button Text" field.

### 2. Via Filter
```php
add_filter('openid-connect-generic-login-button-text', function($text) {
    return 'Login with Company SSO';
});
```

**See Also:**
- [Login Button Text setting](admin/Settings-Reference#login-button-text)
- [Login button text filter](developer/Hooks-and-Filters-Reference#openid-connect-generic-login-button-text)

---

## How do I restrict who can log in?

Use the `openid-connect-generic-user-login-test` filter:

```php
add_filter('openid-connect-generic-user-login-test', function($result, $user_claim) {
    // Example: Only allow @company.com emails
    if (isset($user_claim['email'])) {
        $email_parts = explode('@', $user_claim['email']);
        $domain = $email_parts[1] ?? '';

        if ($domain !== 'company.com') {
            return false; // Block login
        }
    }

    return $result;
}, 10, 2);
```

**See Also:**
- [User login test filter](developer/Hooks-and-Filters-Reference#openid-connect-generic-user-login-test)
- [Block users from specific domains example](developer/Code-Examples-By-Use-Case#block-users-from-specific-domains)
- [More access control examples](developer/Code-Examples-By-Use-Case#security--access-control)

---

## How do I map IDP groups to WordPress roles?

Use the `openid-connect-generic-update-user-using-current-claim` action:

```php
add_action('openid-connect-generic-update-user-using-current-claim', function($user, $user_claim) {
    if (!empty($user_claim['groups'])) {
        if (in_array('admins', $user_claim['groups'])) {
            $user->set_role('administrator');
        } elseif (in_array('editors', $user_claim['groups'])) {
            $user->set_role('editor');
        }
    }
}, 10, 2);
```

**See Also:**
- [Role mapping example](developer/Code-Examples-By-Use-Case#role-mapping-from-idp-groups)
- [Azure AD role mapping guide](Azure-AD-Role-Mapping)
- [Update user claim hook](developer/Hooks-and-Filters-Reference#openid-connect-generic-update-user-using-current-claim)

---

## Why is authentication failing?

Common causes and solutions:

### 1. Token Validation Failed
- **Issue:** Invalid issuer or JWT signature verification failed
- **Solution:** Configure JWKS URI and verify Issuer setting
- **See:** [Token validation errors](admin/Troubleshooting-Common-Issues#token-validation-errors)

### 2. State Not Found or Expired
- **Issue:** OAuth state timeout or cache issue
- **Solution:** Increase State Time Limit or check object caching
- **See:** [State not found troubleshooting](admin/Troubleshooting-Common-Issues#state-not-found-or-state-expired)

### 3. SSL Certificate Problems
- **Issue:** Cannot verify IDP's SSL certificate
- **Solution:** Fix SSL certificates (production) or enable "Disable SSL Verify" (dev only)
- **See:** [SSL certificate problems](admin/Troubleshooting-Common-Issues#ssl-certificate-problems)

### 4. User Creation Failed
- **Issue:** Email already exists or creation disabled
- **Solution:** Enable "Link Existing Users" or "Create user if does not exist"
- **See:** [User creation issues](admin/Troubleshooting-Common-Issues#user-creation-issues)

**See Also:**
- [Troubleshooting Common Issues](admin/Troubleshooting-Common-Issues) - Complete troubleshooting guide
- [Logging and Debugging](admin/Troubleshooting-Common-Issues#logging-and-debugging)

---

## How do I enable debugging/logging?

1. **Enable plugin logging:**
   - Go to **Dashboard > Settings > OpenID Connect Client**
   - Scroll to **Log Settings**
   - Check **Enable Logging**
   - View logs at bottom of settings page

2. **Enable WordPress debugging:**
   ```php
   // Add to wp-config.php
   define('WP_DEBUG', true);
   define('WP_DEBUG_LOG', true);
   define('WP_DEBUG_DISPLAY', false);
   ```

3. **View debug log:**
   ```bash
   tail -f wp-content/debug.log
   ```

**See Also:**
- [Enable Logging setting](admin/Settings-Reference#enable-logging)
- [Logging and Debugging guide](admin/Troubleshooting-Common-Issues#logging-and-debugging)

---

## Can I use this plugin with multiple IDPs?

The plugin supports one IDP at a time. For multiple IDPs:

1. **IDP-side federation:** Configure your primary IDP to federate with other IDPs
2. **Multiple plugins:** Use separate authentication plugins for each IDP
3. **Custom solution:** Build custom authentication using WordPress hooks

**See Also:**
- [Identity Provider Configuration](admin/Identity-Provider-Configuration#multiple-idps)

---

## How do I secure my Client Secret?

**Best practices:**

1. **Use PHP constants** (recommended):
   ```php
   // In wp-config.php
   define('OIDC_CLIENT_SECRET', 'your-secret-here');
   ```

2. **Use environment variables**:
   ```php
   // In wp-config.php
   define('OIDC_CLIENT_SECRET', getenv('OIDC_CLIENT_SECRET'));
   ```

3. **Never commit secrets to version control**:
   - Add wp-config.php to .gitignore
   - Use .env files (with .gitignore)

**See Also:**
- [Configuration: Environment Variables & Constants](admin/Configuration-Environment-Variables-Constants)
- [Client Secret setting](admin/Settings-Reference#client-secret-key)

---

## What hooks and filters are available?

The plugin provides 22 hooks for customization:

**Most Popular:**
- `openid-connect-generic-user-login-test` - Control who can log in
- `openid-connect-generic-user-creation-test` - Control who can create accounts
- `openid-connect-generic-update-user-using-current-claim` - Update user data on login
- `openid-connect-generic-user-create` - React to new user creation
- `openid-connect-generic-redirect-user-back` - Custom post-login redirects

**See Also:**
- [Hooks & Filters Reference](developer/Hooks-and-Filters-Reference) - Complete documentation
- [Code Examples by Use Case](developer/Code-Examples-By-Use-Case) - Practical code recipes

---

## Related Documentation

### For WordPress Administrators
- **[Quick Start](Home#quick-start)** - Get started in 5 minutes
- **[Settings Reference](admin/Settings-Reference)** - All 31 settings documented
- **[Environment Variables & Constants](admin/Configuration-Environment-Variables-Constants)** - Lock settings via code
- **[Identity Provider Configuration](admin/Identity-Provider-Configuration)** - IDP setup guidance
- **[Troubleshooting Common Issues](admin/Troubleshooting-Common-Issues)** - Fix problems

### For Site Developers
- **[Hooks & Filters Reference](developer/Hooks-and-Filters-Reference)** - All 22 hooks with examples
- **[Code Examples by Use Case](developer/Code-Examples-By-Use-Case)** - Copy-paste code recipes
- **[Shortcodes](Shortcodes)** - Display user info and login buttons

### Identity Provider Guides
- [Azure AD](Identity-Provider-Configuration:-Microsoft-Azure-Active-Directory(AD))
- [Google Workspace](Identity-Provider-Configuration:-Google-Workspace-(G-Suite-Google-Apps))
- [Keycloak](Identity-Provider-Configuration:-Keycloak)
- [Amazon Cognito](Identity-Provider-Configuration:-Amazon-Cognito)
- [Oracle IDCS](Identity-Provider-Configuration:-Oracle-Identity-Cloud-Service-(IDCS))