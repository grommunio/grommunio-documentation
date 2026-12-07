---
title: "authmgr(4gx)"
description: "authmgr — Demultiplexer for authentication requests"
sidebar:
  order: 50
---

## Name

authmgr — Demultiplexer for authentication requests

## Description

authmgr is a component that, for mail account authentication, dynamically selects the authentication backend per user account.

## Configuration directives

The following directives are recognized when they are in /etc/gromox/gromox.cfg:

<dfn class="gx-param">auth_cred_caching</dfn>  
Remember successful password verifications for this amount of time. A login with the same password for the same account is then accepted without consulting the backend (LDAP, PAM, MySQL password column). The account is still looked up in MySQL first, so a disabled or deleted user is rejected right away. The cached entry is tied to the user id and to the presence of an externid, so a re-created account or a change of externid drops it as well. A different password always goes to the backend. After a password change or an account lock in the backend, the previous password stays accepted until the cached entry expires or the process is reloaded with SIGHUP. The per-connection cache <strong>http_basic_auth_cred_caching</strong> of <strong>http</strong>(8gx) is independent of this one. Setting the value to 0 disables the cache.\
<span class="gx-deflabel">Default:</span> <span class="gx-default">1 minute</span>

<dfn class="gx-param">auth_fail_delay</dfn>  
The amount of time to wait after a failed authentication attempt (unknown user or rejected password). When the MySQL database itself is unavailable, the delay is also added, which mitigates a little what could otherwise be an authentication storm. Users which are externally managed (e.g. in LDAP) are exempt from auth_fail_delay in Gromox, since the expectation is that the LDAP Bind operation already inserts a delay of its own. Setting the value to 0 disables the delay. Per-username banning by <strong>user_filter</strong>(4gx) applies regardless of this setting. Subsecond resolution is available.\
<span class="gx-deflabel">Default:</span> <span class="gx-default">1s</span>

<dfn class="gx-param">auth_backend_selection</dfn>  
This controls how authmgr will verify passwords supplied with login operations. See the "Authentication modes" section below for details.\
Available: <em>deny_all</em>, <em>allow_all</em>, <em>ldap</em>, <em>pam</em>\
<span class="gx-deflabel">Default:</span> <span class="gx-default">ldap</span>

## Authentication modes

- <em>deny_all</em>: every attempt at authentication is rejected. This is at best useful for testing. This also implies auth_fail_delay=0.

- <em>allow_all</em>: every attempt at authentication (provided the user exists) is permitted. This may be handy when doing the initial mass-import of mailboxes via external IMAP-to-IMAP synchronization utilities such as imapsync without needing to know user passwords.

- <em>ldap</em> (old name: <strong>externid</strong>): authmgr will selectively pick LDAP/MySQL, depending on whether the externid column in the user database has a value (the empty string is also a value) or is NULL. The particular value is ignored and only meaningful to the importer.

- <em>pam</em>: for a user whose externid column has a value, authmgr verifies the password through PAM. authmgr rejects a user whose externid column is NULL, and does not use the MySQL password column. The PAM service name will be "gromox". Be sure that pam_gromox.so is <strong>not</strong> invoked as part of that PAM service stack, or it will lead to infinite recursion.

## Signals

Upon receipt of SIGHUP, configuration files are re-read, but only a few select directives can be changed this way, as many parts do not implement reload. A reload also discards the credential cache of auth_cred_caching.

## OAuth 2.0 / Bearer token authentication

The auth_login_token service validates static key JSON Web Tokens (JWTs) for PHP-MAPI web single sign-on (SSO). HTTP OAuth uses the separate auth_login_oidc service provided by <strong>oidc_adaptor</strong>(4gx). Enabling it does not replace the web SSO verifier. See <strong>gromox-oidc</strong>(7gx) for configuration and Outlook compatibility limits.

## See also

<strong>gromox</strong>(7), <strong>gromox-oidc</strong>(7gx), <strong>ldap_adaptor</strong>(4gx), <strong>mysql_adaptor</strong>(4gx), <strong>oidc_adaptor</strong>(4gx)
