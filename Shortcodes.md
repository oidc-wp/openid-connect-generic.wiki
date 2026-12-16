# Shortcodes

## When to Use Shortcodes

Use these shortcodes when:
- The plugin's automatic login button doesn't appear (custom login pages, themes)
- You want to place login buttons in custom locations (pages, widgets, headers)
- You need custom styling that the default button doesn't support
- You want the button only where you place it: set [[Login Type|Settings-Reference#login-type]] to Shortcode Only to leave it off the login form

---

## Login Button - `[openid_connect_generic_login_button]`

This will place a link on the page with some simple styling.

### Attributes

Most parts of the login URL generated with the button/link are configurable as shortcode attributes, but it's uncommon to need to modify more than just the `redirect_to` attribute. Any attribute not provided in the shortcode will use the plugin settings.

* `button_text` - Change the text of the button.
* `endpoint_login` - IDP login endpoint
* `scope` - Authorization scopes
* `client_id` - Client ID
* `redirect_uri` - The WordPress URI the IDP uses to authenticate the request
* `redirect_to` - After login, where the visitor should be redirected to on the WordPress site

### Example

```
[openid_connect_generic_login_button button_text="My custom button"]
```

## Login URL - `[openid_connect_generic_auth_url]`

For great styling flexibility, this shortcode will provide just the login URL.

### Attributes

Most parts of the login URL are configurable as shortcode attributes, but it's uncommon to need to modify more than just the `redirect_to` attribute. Any attribute not provided in the shortcode will use the plugin settings.

* `endpoint_login` - IDP login endpoint
* `scope` - Authorization scopes
* `client_id` - Client ID
* `redirect_uri` - The WordPress URI the IDP uses to authenticate the request
* `redirect_to` - After login, where the visitor should be redirected to on the WordPress site

### Example

```html
<a href="[openid_connect_generic_auth_url redirect_to='/some-page-on-the-wordpress-site/']">Login</a>
```

---

## Related Documentation

- [[Login Button Text setting|Settings-Reference#login-button-text]] - Customize button text globally
- [[Login Type setting|Settings-Reference#login-type]] - Configure auto-login vs button mode
- [[Troubleshooting: Login Button Not Appearing|Troubleshooting-Common-Issues#login-button-not-appearing]]
