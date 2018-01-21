![](https://yadi.sk/d/jktyVG4o3Rdowp)
On every request in _AuthHttpModule_ handle
r _OnAuthenticateRequest_ is invoked, which create _IAuthentication_ instance and initialize _HttpContext_ property there.

***

**Login:**
1. Fill email and password fields.
2. _AuthenticationController.Index_ check if there is user with the credentials. If there is, than IAuthentication packes credentials in _FormsAuthenticationTicket_, encriptes and set result in cookie.
3._IAuthentication.CurrentUser_ now isn't empty and partial view _UserLogin_ changed.

**Logout:** delete from response cookie with credentials -> delete cookie on client side.

***
MSDN says:

_System.Web.Security.**FormsAuthenticationTicket**_ is used to create an object that represents the authentication ticket that is used by forms authentication to identify an authenticated user. 

_System.Security.Principal.**IIdentity**_ object represents the user on whose behalf the code is running.

_System.Security.Principal.**IPrincipal**_ object represents the security context of the user on whose behalf the code is running, including that user's identity (IIdentity) and any roles to which they belong.

