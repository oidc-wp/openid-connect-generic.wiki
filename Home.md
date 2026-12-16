A simple client that provides SSO or opt-in authentication against a generic OAuth2 Server implementation.

## Description

This plugin allows to authenticate users against OpenID Connect OAuth2 API with Authorization Code Flow.
Once installed, it can be configured to automatically authenticate users (SSO), or provide a "Login with OpenID Connect"
button on the login form. After consent has been obtained, an existing user is automatically logged into WordPress, while
new users are created in WordPress database.

## Quick Start

Get up and running with OpenID Connect in 5 minutes:

### 1. Install the Plugin

Install via WordPress.org plugin repository (search for "OpenID Connect Generic Client") or manually upload to `/wp-content/plugins/`. A copy downloaded from GitHub needs one extra step; see [Installing from Source](#installing-from-source).

### 2. Gather IDP Information

From your Identity Provider (Azure AD, Google, Keycloak, etc.), you'll need:
- **Client ID** - Your application identifier
- **Client Secret** - Your application secret key
- **Authorization Endpoint** - Login URL
- **Token Endpoint** - Token validation URL
- **Userinfo Endpoint** - User information URL

Most IDPs provide these in their OpenID Connect discovery document at `https://your-idp.com/.well-known/openid-configuration`.

### 3. Configure Basic Settings

1. Go to **Settings > OpenID Connect Client** in WordPress admin
2. Enter your IDP information:
   - Client ID
   - Client Secret
   - Scope (typically: `openid email profile`)
   - Login Endpoint URL
   - Userinfo Endpoint URL
   - Token Validation Endpoint URL
3. Choose **Login Type**:
   - **Button** - Adds "Login with OpenID Connect" button to wp-login.php
   - **Auto Login (SSO)** - Automatically redirects to IDP

### 4. Test Authentication

1. Log out of WordPress
2. Visit your login page
3. Click the OpenID Connect button (or get auto-redirected)
4. Authenticate with your IDP
5. You should be logged into WordPress

### Next Steps

- **[[Configure all settings|Settings-Reference]]** - Explore 31+ configuration options
- **[[Set up environment variables|Configuration-Environment-Variables-Constants]]** - Use constants for production
- **[[Customize with hooks|Hooks-and-Filters-Reference]]** - Extend authentication behavior
- **[[Troubleshoot issues|Troubleshooting-Common-Issues]]** - Common problems & solutions

---

## I Want To...

### 🔧 Configure the Plugin (WordPress Admins)

You're a WordPress administrator setting up authentication.

**Start here:**
- **[[Settings Reference|Settings-Reference]]** - Understand all 34 plugin settings
- **[[Environment Variables & Constants|Configuration-Environment-Variables-Constants]]** - Lock down settings for production
- **[[Identity Provider Configuration|Identity-Provider-Configuration]]** - General IDP setup guidance
- **[[Troubleshooting Common Issues|Troubleshooting-Common-Issues]]** - Fix authentication problems

**Popular IDP guides:**
- [[Azure AD|Identity-Provider-Configuration:-Microsoft-Azure-Active-Directory(AD)]]
- [[Google Workspace|Identity-Provider-Configuration:-Google-Workspace-(G-Suite-Google-Apps)]]
- [[Keycloak|Identity-Provider-Configuration:-Keycloak]]
- [[Amazon Cognito|Identity-Provider-Configuration:-Amazon-Cognito]]
- [[Oracle IDCS|Identity-Provider-Configuration:-Oracle-Identity-Cloud-Service-(IDCS)]]

### 🎨 Customize & Extend (Site Developers)

You're a developer extending the plugin for custom requirements.

**Start here:**
- **[[Hooks & Filters Reference|Hooks-and-Filters-Reference]]** - All 24 hooks with working examples
- **[[Code Examples by Use Case|Code-Examples-By-Use-Case]]** - Copy-paste code recipes

**Common customizations:**
- Control who can log in (domain restrictions, role-based access)
- Sync user data with external systems (CRM, HR, analytics)
- Custom role mapping from IDP claims
- Enhanced logging and audit trails
- Session management and security controls

**Other resources:**
- **[[Shortcodes]]** - Display user information and login buttons
- **[[FAQ]]** - Frequently asked questions

---

## Installation

### WordPress.org Plugin Repository

1. Go to "Plugins" in your WordPress dashboard.
2. Click on "Add New".
3. Search for the plugin using "OpenID Connect Generic Client".
4. Click the "Install Now" button.
5. "Activate" the plugin.

### Manual

1. Download the plugin from [WordPress.org](https://wordpress.org/plugins/daggerhart-openid-connect-generic/)
1. Upload to the `/wp-content/plugins/` directory
1. Activate the plugin
1. Visit Settings > OpenID Connect Client and configure to meet your needs

### Installing with Composer

- **WPackagist:** `composer require wpackagist-plugin/daggerhart-openid-connect-generic` installs the WordPress.org package.
- **Packagist:** `composer require daggerhart/openid-connect-generic` installs the plugin's dependencies in your project's `vendor/` folder, so your site must load the project's `vendor/autoload.php` (Bedrock does). Supported from 3.12.0.

### Installing from Source

The GitHub repository and its "Download ZIP" button contain the source code, without the `vendor/` folder the plugin needs. Activating that copy fails with a fatal error about `vendor/autoload.php`.

To run the plugin from source, install its dependencies with [Composer](https://getcomposer.org/) in the plugin folder before activating it:

```bash
cd wp-content/plugins/openid-connect-generic
composer install --no-dev
```

