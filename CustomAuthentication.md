![](https://s-cdn.sportbox.ru/images/styles/upload/fp_fotos/50/a7/340d5911c3514060094bc6d02932bdef59f814474eb0b879358197.jpg)

On every request in _AuthHttpModule_ handler _OnAuthenticateRequest_ is invoked, which create _IAuthentication_ instance and initialize _HttpContext_ property there.

**Login:**
1. Fill email and password fields
2. _AuthenticationController.Index_ check if there is user with the credentials. If there is, than IAuthentication packes credentials in _FormsAuthenticationTicket_, encriptes and set result in cookie.
3._IAuthentication.CurrentUser_ now isn't empty and partial view _UserLogin_ changed.

**Logout:** delete from response cookie with credentials.

