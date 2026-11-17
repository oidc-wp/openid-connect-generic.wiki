# Multisite

How the plugin behaves on a WordPress multisite network, and how to give every site the same IDP configuration.

**For WordPress Administrators:** Read this before network-activating the plugin.

---

## Settings Are Stored per Site

Each site on the network has its own plugin settings and its own log. Network-activating the plugin doesn't share a configuration: each site's **Settings > OpenID Connect Client** page starts empty.

To configure every site the same way, define the settings as constants in `wp-config.php`. The whole network shares `wp-config.php`, so the constants apply to every site, and the matching fields are disabled on each site's settings page.

```php
// In wp-config.php, before "That's all, stop editing!"
define( 'OIDC_LOGIN_TYPE', 'button' );
define( 'OIDC_CLIENT_ID', 'your-client-id' );
define( 'OIDC_CLIENT_SECRET', 'your-client-secret' );
define( 'OIDC_CLIENT_SCOPE', 'openid email profile' );
define( 'OIDC_ENDPOINT_LOGIN_URL', 'https://idp.example.com/authorize' );
define( 'OIDC_ENDPOINT_TOKEN_URL', 'https://idp.example.com/token' );
define( 'OIDC_ENDPOINT_USERINFO_URL', 'https://idp.example.com/userinfo' );
define( 'OIDC_ENDPOINT_JWKS_URL', 'https://idp.example.com/.well-known/jwks.json' );
define( 'OIDC_ISSUER', 'https://idp.example.com' );
define( 'OIDC_CREATE_IF_DOES_NOT_EXIST', true );
```

Settings without a constant (such as the identity and display name claim keys) are still set on each site. See [[Settings Without Constants|Configuration-Environment-Variables-Constants#settings-without-constants]].

**Note:** A field disabled by a constant still shows its value on the settings page, including the Client Secret, to anyone who can open that page.

---

## Register Each Site's Redirect URI

Each site sends its own redirect URI to the IDP:

- Default: `https://site.example.com/wp-admin/admin-ajax.php?action=openid-connect-authorize`
- With [[Alternate Redirect URI|Settings-Reference#alternate-redirect-uri]] enabled: `https://site.example.com/openid-connect-authorize`

Add the redirect URI of every site that uses the plugin to the client in your IDP. Many IDPs, including Microsoft Entra ID, don't accept wildcard redirect URIs, so new sites need to be added as they're created.

---

## Users and Roles

WordPress users belong to the whole network, and the plugin links an IDP identity to a network user, not to one site.

- **First login creates the user** (with **Create user if does not exist** on) and adds them to the site they signed in on, with that site's default role.
- **Logging in to another site** uses the same WordPress user. The plugin doesn't add them to that site or give them a role there. Manage site membership and roles in **Network Admin > Users**, or with a hook.

To add users to each site they sign in to with that site's default role, use the `openid-connect-generic-user-logged-in` action:

```php
/**
 * Add OpenID Connect users to the current site on login.
 *
 * @param WP_User $user The user who logged in.
 */
add_action( 'openid-connect-generic-user-logged-in', function ( $user ) {
	if ( ! is_multisite() || is_user_member_of_blog( $user->ID ) ) {
		return;
	}

	add_user_to_blog( get_current_blog_id(), $user->ID, get_option( 'default_role' ) );
} );
```

Put it in a must-use plugin (`wp-content/mu-plugins/`) so it runs on every site. Only use it if everyone who can sign in to your IDP should have access to every site on the network.

---

## Related Documentation

- [[Environment Variables & Constants|Configuration-Environment-Variables-Constants]] - All available constants
- [[Settings Reference|Settings-Reference]] - What each setting does
- [[Hooks & Filters Reference|Hooks-and-Filters-Reference]] - `openid-connect-generic-user-logged-in` and other hooks
- [[Identity Provider Configuration|Identity-Provider-Configuration]] - Registering redirect URIs with your IDP
