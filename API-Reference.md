## Functions

<dl>
<dt><a href="#signOut">signOut()</a></dt>
<dd><p>Sign out the currently signed in user.
Removes all data stored in the localStorage that&#39;s associated with the user.</p>
</dd>
<dt><a href="#authorizedRequest">authorizedRequest(resource, init)</a></dt>
<dd><p>Uses native fetch, but adds authorization headers otherwise the API is exactly the same as native fetch.</p>
</dd>
<dt><a href="#signInWithCustomToken">signInWithCustomToken(token)</a></dt>
<dd><p>Signs in or signs up a user by exchanging a custom Auth token.</p>
</dd>
<dt><a href="#signInWithProvider">signInWithProvider(options)</a></dt>
<dd><p>Start auth flow of a federated Id provider.
Will redirect the page to the federated login page.</p>
</dd>
<dt><a href="#handleSignInRedirect">handleSignInRedirect()</a></dt>
<dd><p>Handles all sign in flows that complete via redirects.
Fails silently if no redirect was detected.</p>
</dd>
<dt><a href="#signUp">signUp([email], [password])</a></dt>
<dd><p>Signs up with email and password or anonymously when no arguments are passed.
Automatically signs the user in on completion.</p>
</dd>
<dt><a href="#signInWithPassword">signInWithPassword(email, password)</a></dt>
<dd><p>Signs in a user with email and password.</p>
</dd>
<dt><a href="#signInWithEmailLink">signInWithEmailLink(oobCode, email)</a></dt>
<dd><p>Signs in or signs up a user with a out-of-band code from an email link.
If a user does not exist with the given email address, a user record will be created.</p>
</dd>
<dt><a href="#sendOobCode">sendOobCode(requestType, [email])</a> ⇒ <code>Promise</code></dt>
<dd><p>Sends an out-of-band confirmation code for an account.
Can be used to reset a password, to verify an email address and send a Sign-in email link.
The <code>email</code> argument is not needed only when verifying an email(In that case it will be completely ignored, even if specified), otherwise it is required.</p>
</dd>
<dt><a href="#resetPassword">resetPassword(code)</a> ⇒ <code>string</code></dt>
<dd><p>Sets a new password by using a reset code.
Can also be used to very oobCode by not passing a password.</p>
</dd>
<dt><a href="#fetchProvidersForEmail">fetchProvidersForEmail(email)</a> ⇒ <code><a href="#ProvidersForEmailResponse">ProvidersForEmailResponse</a></code></dt>
<dd><p>Returns info about all providers associated with a specified email.</p>
</dd>
<dt><a href="#fetchProfile">fetchProfile([tokenManager])</a> ⇒ <code>Object</code></dt>
<dd><p>Gets the user data from the server, and updates the local caches.</p>
</dd>
<dt><a href="#updateProfile">updateProfile(newData)</a></dt>
<dd><p>Update user&#39;s profile.</p>
</dd>
<dt><a href="#deleteAccount">deleteAccount()</a></dt>
<dd><p>Deletes the currently logged in account and logs out.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#ProviderOptions">ProviderOptions</a> : <code>Object</code></dt>
<dd><p>Settings object for an IDP(Identity Provider).</p>
</dd>
<dt><a href="#ProvidersForEmailResponse">ProvidersForEmailResponse</a> : <code>Object</code></dt>
<dd><p>Object response from a &quot;fetchProvidersForEmail&quot; request.</p>
</dd>
<dt><a href="#oauthFlowOptions">oauthFlowOptions</a> : <code>Object</code></dt>
<dd><p>Setting object for the &quot;startOauthFlow&quot; method.</p>
</dd>
</dl>

<a name="signOut"></a>

## signOut()
Sign out the currently signed in user.
Removes all data stored in the localStorage that's associated with the user.

**Kind**: global function
<a name="authorizedRequest"></a>

## authorizedRequest(resource, init)
Uses native fetch, but adds authorization headers otherwise the API is exactly the same as native fetch.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| resource | <code>Request</code> \| <code>Object</code> \| <code>string</code> | the resource to send the request to, or an options object. |
| init | <code>Object</code> | an options object. |

<a name="signInWithCustomToken"></a>

## signInWithCustomToken(token)
Signs in or signs up a user by exchanging a custom Auth token.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| token | <code>string</code> | The custom token. |

<a name="signInWithProvider"></a>

## signInWithProvider(options)
Start auth flow of a federated Id provider.
Will redirect the page to the federated login page.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>oauthFlowOptions</code>](#oauthFlowOptions) \| <code>string</code> | An options object, or a string with the name of the provider. |

<a name="handleSignInRedirect"></a>

## handleSignInRedirect()
Handles all sign in flows that complete via redirects.
Fails silently if no redirect was detected.

**Kind**: global function
<a name="signUp"></a>

## signUp([email], [password])
Signs up with email and password or anonymously when no arguments are passed.
Automatically signs the user in on completion.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| [email] | <code>string</code> | The email for the user to create. |
| [password] | <code>string</code> | The password for the user to create. |

<a name="signInWithPassword"></a>

## signInWithPassword(email, password)
Signs in a user with email and password.

**Kind**: global function

| Param | Type |
| --- | --- |
| email | <code>string</code> |
| password | <code>string</code> |

<a name="signInWithEmailLink"></a>

## signInWithEmailLink(oobCode, email)
Signs in or signs up a user with a out-of-band code from an email link.
If a user does not exist with the given email address, a user record will be created.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| oobCode | <code>string</code> | The out-of-band code from the email link. |
| email | <code>string</code> | The email address the sign-in link was sent to. |

<a name="sendOobCode"></a>

## sendOobCode(requestType, [email]) ⇒ <code>Promise</code>
Sends an out-of-band confirmation code for an account.
Can be used to reset a password, to verify an email address and send a Sign-in email link.
The `email` argument is not needed only when verifying an email(In that case it will be completely ignored, even if specified), otherwise it is required.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| requestType | <code>&#x27;PASSWORD\_RESET&#x27;</code> \| <code>&#x27;VERIFY\_EMAIL&#x27;</code> \| <code>&#x27;EMAIL\_SIGNIN&#x27;</code> | The type of out-of-band (OOB) code to send. |
| [email] | <code>string</code> | When the `requestType` is `PASSWORD_RESET` you need to provide an email address, else it will be ignored. |

<a name="resetPassword"></a>

## resetPassword(code) ⇒ <code>string</code>
Sets a new password by using a reset code.
Can also be used to very oobCode by not passing a password.

**Kind**: global function
**Returns**: <code>string</code> - The email of the account to which the code was issued.

| Param | Type |
| --- | --- |
| code | <code>string</code> |

<a name="fetchProvidersForEmail"></a>

## fetchProvidersForEmail(email) ⇒ [<code>ProvidersForEmailResponse</code>](#ProvidersForEmailResponse)
Returns info about all providers associated with a specified email.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| email | <code>string</code> | The user's email address. |

<a name="fetchProfile"></a>

## fetchProfile([tokenManager]) ⇒ <code>Object</code>
Gets the user data from the server, and updates the local caches.

**Kind**: global function
**Throws**:

- Will throw if the user is not signed in.


| Param | Type | Description |
| --- | --- | --- |
| [tokenManager] | <code>Object</code> | Only when not logged in. |

<a name="updateProfile"></a>

## updateProfile(newData)
Update user's profile.

**Kind**: global function
**Throws**:

- Will throw if the user is not signed in.


| Param | Type | Description |
| --- | --- | --- |
| newData | <code>Object</code> | An object with the new data to overwrite. |

<a name="deleteAccount"></a>

## deleteAccount()
Deletes the currently logged in account and logs out.

**Kind**: global function
**Throws**:

- Will throw if the user is not signed in.

<a name="ProviderOptions"></a>

## ProviderOptions : <code>Object</code>
Settings object for an IDP(Identity Provider).

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| options.name | <code>string</code> | The name of the provider in lowercase. |
| [options.scope] | <code>string</code> | The scopes for the IDP, this is optional and defaults to "openid email". |

<a name="ProvidersForEmailResponse"></a>

## ProvidersForEmailResponse : <code>Object</code>
Object response from a "fetchProvidersForEmail" request.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| allProviders | <code>Array.&lt;string&gt;</code> | All providers the user has once used to do federated login |
| registered | <code>boolean</code> | All sign-in methods this user has used. |
| sessionId | <code>string</code> | Session ID which should be passed in the following verifyAssertion request |
| signinMethods | <code>Array.&lt;string&gt;</code> | All sign-in methods this user has used. |

<a name="oauthFlowOptions"></a>

## oauthFlowOptions : <code>Object</code>
Setting object for the "startOauthFlow" method.

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| provider | <code>string</code> |  | Name of the provider to use. |
| [context] | <code>string</code> |  | A string that will be returned after the Oauth flow is finished, should be used to retain context. |
| [linkAccount] | <code>boolean</code> | <code>false</code> | Whether to link this oauth account with the current account. defaults to false. |