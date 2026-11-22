**IDP Reference Resources**

* [ZITADEL Documentation](https://zitadel.com/docs)
* [ZITADEL Console - Applications](https://zitadel.com/docs/guides/manage/console/applications-overview)
* [ZITADEL Console - Organizations](https://zitadel.com/docs/guides/manage/console/organizations-overview)
* [ZITADEL - Log in with OpenID Connect](https://zitadel.com/docs/guides/integrate/login/oidc)

# Overview

This guide is a starting point for a known working ZITADEL configuration for the OpenID Connect Generic plugin. It was contributed by [@mffap](https://github.com/mffap) of the ZITADEL team in [#452](https://github.com/oidc-wp/openid-connect-generic/issues/452) and updated for the current plugin settings.

The setup was done on [ZITADEL Cloud](https://zitadel.com) with a multi-tenant setup, which requires creating an organization first. For a single-tenant setup, follow the same steps and leave out the organization scope.

Replace `example.com` in the examples below with your site's address.

# ZITADEL Configuration

1. Log in to the ZITADEL Console as a manager and switch to the organization you will use for authentication. Go to **Projects**, click **Create New Project**, give the project a name, then save and continue.
2. Under **General**, click **New** to create an application, and tick **I'm a pro. Skip this wizard**. Enter a name and choose **Web** as the application type.<br>[[ZITADEL Create Application Screen|/images/zitadel_0_create_application.png]]
3. Enter these settings:
   * **Grant Types:** `Authorization Code`
   * **Response Types:** `Code`
   * **Authentication Method:** `Post`. The plugin sends the client secret in the body of the token request. (The screenshot above shows `Basic`.)
   * **Redirect URIs:** `https://example.com/wp-admin/admin-ajax.php?action=openid-connect-authorize`. The plugin's settings page shows the exact redirect URI for your site.
   * **Post Logout URIs:** `https://example.com/wp-login.php?loggedout=true&wp_lang=en_US`. This is the address the plugin sends after logout; ZITADEL only redirects back to addresses listed here.
4. Click **Create**, and save the Client ID and Client Secret.
5. On the next screen, enable **Refresh Token** and save.

# WordPress OpenID Connect Generic Plugin Configuration

## Endpoints

ZITADEL publishes its endpoints in its discovery document:

> `https://{your_zitadel_domain}/.well-known/openid-configuration`

Enter that address in the plugin's discovery import on the settings page to fill in the endpoints, JWKS URI and Issuer, or copy them from the document by hand.

## Scopes

Besides the standard scopes `openid email profile offline_access`, ZITADEL uses two reserved scopes:

* `urn:zitadel:iam:org:id:{your_organization_id}` logs the user in to that organization, and the user must be a member of it. Replace `{your_organization_id}` with the organization's ID, labeled "Resource Id" in the Console. Leave this scope out for a single-tenant setup.<br>[[ZITADEL Organization Resource Id|/images/zitadel_1_organization_id.png]]
* `urn:zitadel:iam:org:project:roles` adds the user's roles in the project to the claims. The plugin doesn't map roles to WordPress roles by itself; see [#444](https://github.com/oidc-wp/openid-connect-generic/issues/444).

## Plugin Settings

1. **Client ID** and **Client Secret Key:** the values saved in step 4 above.
2. **OpenID Scope:** `openid email profile offline_access urn:zitadel:iam:org:id:{your_organization_id} urn:zitadel:iam:org:project:roles`, with your organization's ID.
3. **Endpoints, JWKS URI and Issuer:** from the discovery document.
4. **End Session Endpoint URL:** the `end_session_endpoint` from the discovery document, so logging out of WordPress also ends the ZITADEL session.
5. **Identity Key:** `preferred_username`.
6. **Nickname Key:** `preferred_username`, `name` or `sub`.
7. **Email Formatting:** `{email}`.
8. **Enable Refresh Token:** checked.
9. **Create user if does not exist:** checked, if WordPress should create users automatically on their first login.

With this setup, users can log in with ZITADEL, and logging out of WordPress also logs them out of ZITADEL and returns them to the WordPress login screen.

# Related Documentation

- [[Identity Provider Configuration|Identity-Provider-Configuration]]
- [[Settings Reference|Settings-Reference]]
- [[Troubleshooting Common Issues|Troubleshooting-Common-Issues]]
