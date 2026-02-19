# Code Examples by Use Case

Practical, copy-paste-ready code snippets for common OpenID Connect customization scenarios.

**For Site Developers:** These examples show OIDC-specific customizations using the plugin's hooks and filters.

**Related Documentation:**
- [[developer/Hooks-and-Filters-Reference|Hooks & Filters Reference]] - Complete hook documentation
- [[admin/Settings-Reference|Settings Reference]] - Plugin settings
- [[FAQ]] - Frequently asked questions

---

## Table of Contents

### User Management
- [Role Mapping from IDP Groups](#role-mapping-from-idp-groups)
- [Block Users from Specific Domains](#block-users-from-specific-domains)

### Security & Access Control
- [Prevent Concurrent Sessions](#prevent-concurrent-sessions)

### Integration & Customization
- [Custom Session Duration by Role](#custom-session-duration-by-role)

---

## User Management

### Role Mapping from IDP Groups

Map IDP groups to WordPress roles automatically on every login.

```php
/**
 * Update user role based on IDP groups claim
 */
add_action('openid-connect-generic-update-user-using-current-claim', function($user, $user_claim) {
    // Get groups from IDP claim
    $user_groups = isset($user_claim['groups']) && is_array($user_claim['groups']) ?
        $user_claim['groups'] :
        [];

    // Define your group-to-role mapping
    $role_mapping = [
        'administrator' => ['wordpress-admins', 'it-admins'],
        'editor'        => ['content-editors', 'marketing'],
        'author'        => ['content-authors'],
        'contributor'   => ['guest-authors'],
    ];

    $assigned_role = 'subscriber'; // Default fallback

    // Find matching role (highest permission wins)
    foreach ($role_mapping as $role => $groups) {
        if (array_intersect($user_groups, $groups)) {
            $assigned_role = $role;
            break;
        }
    }

    // Update role if changed
    $current_role = ! empty($user->roles) ? $user->roles[0] : 'subscriber';

    if ($current_role !== $assigned_role) {
        $user->set_role($assigned_role);
    }
}, 10, 2);
```

**See Also:** [[Azure-AD-Role-Mapping|Azure AD Role Mapping guide]] for detailed Azure-specific example.

---

### Block Users from Specific Domains

Prevent users from certain email domains from logging in or creating accounts.

```php
/**
 * Block login from blacklisted domains
 */
add_filter('openid-connect-generic-user-login-test', function($result, $user_claim) {
    $blocked_domains = [
        'competitor.com',
        'spam-domain.com',
        'temporary-email.net',
    ];

    if (isset($user_claim['email'])) {
        $email_parts = explode('@', $user_claim['email']);
        $domain = isset($email_parts[1]) ? strtolower($email_parts[1]) : '';

        if (in_array($domain, $blocked_domains)) {
            error_log("Login blocked for domain: {$domain}");
            return false;
        }
    }

    return $result;
}, 10, 2);

/**
 * Block account creation from blacklisted domains
 */
add_filter('openid-connect-generic-user-creation-test', function($result, $user_claim) {
    $blocked_domains = [
        'competitor.com',
        'spam-domain.com',
        'temporary-email.net',
    ];

    if (isset($user_claim['email'])) {
        $email_parts = explode('@', $user_claim['email']);
        $domain = isset($email_parts[1]) ? strtolower($email_parts[1]) : '';

        if (in_array($domain, $blocked_domains)) {
            error_log("Account creation blocked for domain: {$domain}");
            return false;
        }
    }

    return $result;
}, 10, 2);
```

---

## Security & Access Control

### Prevent Concurrent Sessions

Allow only one active session per user at a time.

```php
/**
 * Destroy other sessions when user logs in
 */
add_action('openid-connect-generic-user-logged-in', function($user) {
    // Get all sessions for this user
    $sessions = WP_Session_Tokens::get_instance($user->ID);

    // Destroy all existing sessions
    $sessions->destroy_all();

    // Current session will be created after this hook
    error_log("All previous sessions destroyed for user {$user->ID}");
});
```

---

## Integration & Customization

### Custom Session Duration by Role

Different session lengths for different user roles.

```php
add_filter('openid-connect-generic-remember-me', function($remember_me, $user, $token_response, $id_token_claim, $user_claim, $subject_identity) {
    // Role-based session duration
    $role_sessions = [
        'administrator' => true,   // 14 days
        'editor'        => true,   // 14 days
        'author'        => false,  // 2 days
        'contributor'   => false,  // 2 days
        'subscriber'    => false,  // 2 days
    ];

    // Check user's role
    foreach ($user->roles as $role) {
        if (isset($role_sessions[$role])) {
            return $role_sessions[$role];
        }
    }

    return false; // Default: 2 days
}, 10, 6);
```

---

## Getting Help

**Need more examples?**
- [[developer/Hooks-and-Filters-Reference|Hooks & Filters Reference]] - Complete hook documentation
- [Report Issue on GitHub](https://github.com/oidc-wp/openid-connect-generic/issues)
- Check [[FAQ]] for common questions

---

## Related Documentation

- **[[developer/Hooks-and-Filters-Reference|Hooks & Filters Reference]]** - Complete hook documentation
- **[[admin/Settings-Reference|Settings Reference]]** - Plugin settings
- **[[admin/Troubleshooting-Common-Issues|Troubleshooting]]** - Fix common problems
