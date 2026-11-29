# Episode 1 video script: AuthN vs AuthZ, Auth0 + .NET

Target length: about 10 to 11 minutes. Narration is made with Microsoft Clipchamp text to speech and laid over a screen recording.
Rules: never show the client secret or a full token on screen. Use `alice@acme.test`, `vibha@acme.test`, `carol@globex.test` only.

## How to use this with Clipchamp

1. Make **one audio clip per scene**: paste only the text inside that scene's box.
2. Use the same voice, speed and pitch for every clip.
3. Listen to each clip. Some words are spelled the way they should sound (for example "dot net", "pixie" for PKCE). If a word still sounds wrong, change the spelling, not the screen.
4. Record the screen **after** making the audio, and match each action to its clip.
5. Leave a second of silence between scenes, and more while a page loads in the demo.
6. Burned-in captions must use the normal spelling (.NET, PKCE, 401), so correct auto captions.

## Title options

1. AuthN vs AuthZ in .NET with Auth0 (Episode 1)
2. 401 vs 403 Explained: Auth0 + .NET API Permissions
3. Auth0 + .NET from Zero: Login, JWT, Policies (DocShare Series, Ep 1)

## Description

Episode 1: modern authentication and authorization with Auth0 and .NET.
We log in with Auth0, get a JWT access token, and let a .NET API answer 200, 401 or 403 based on the permissions in that token.

Blog post: https://paragmajithia.com/blog/auth0-dotnet/ep1-authn-authz-jwt/
Series page: https://paragmajithia.com/blog/auth0-dotnet/
Code and setup: https://github.com/paragmajithia/auth0-dotnet-series (docs/ep1)

Chapters (estimates, replace with the times from your final edit):
0:00 What we build
1:10 AuthN vs AuthZ
1:50 The login flow
2:45 What is inside a JWT
3:35 Auth0 setup
4:35 The .NET code
7:45 Demo: 200 and 401, with 403 explained
9:30 Limits and wrap-up

All data is fake. Never commit your client secret.

Tags: auth0, dotnet, jwt, oauth, oidc, authentication, authorization, aspnetcore

## Pinned comment

Code and setup steps are in the GitHub repo (docs/ep1). Stuck on the Auth0 dashboard? Tell me the step and the error message. Never paste your client secret.

---

## Scenes

### 1. What we build

**ON SCREEN:** Hero image.

```text
Welcome to episode one of the series on Auth zero and dot net. This video and demo are presented by Parag Majithia. A user logs in, gets a token, and an API decides: yes, no, or who are you?
```

**ON SCREEN:** Preview, no explanation yet: click Login, sign in, click Call API, show the 200 result.

```text
Here is where we are heading. Log in, call the API, and get the documents back. Now let's see how it works.
```

**ON SCREEN:** Blog, the user table under "What you will build". Highlight each row.

```text
Our sample app is DocShare, a pretend document sharing system for two made up companies, Acme and Globex. You are the developer, and you play its users: Alice the owner, Vibha the editor, and Carol the viewer. The four documents are already in the code.
```

**ON SCREEN:** `overview.svg`, whole diagram.

```text
You need a free Auth zero account, the dot net ten S D K, and basic O Auth. Auth zero handles the login page, passwords and token signing, so our app never stores a password.
```

### 2. AuthN vs AuthZ

**ON SCREEN:** The AuthN vs AuthZ table. Highlight one row at a time.

```text
Two words get mixed up all the time. Authentication asks: who are you? Authorization asks: what may you do?

Authentication uses Open I D Connect. It gives the app an I D token about the user. Authorization uses O Auth two. It gives the API an access token.

So Carol logging in is authentication. Carol being allowed to read, but not share, is authorization. The web app reads the I D token. The API only reads the access token.
```

### 3. The login flow

**ON SCREEN:** The "Who is who" table.

```text
There are four players. The user. The client, which is our web app. The authorization server, which is Auth zero. And the resource server, which is our API.
```

**ON SCREEN:** `overview.svg`. Point at arrows 1 to 3.

```text
You open the web app and click Login. The web app sends you to Auth zero, and you sign in there. Auth zero sends you back with a short lived code. The web app swaps that code for tokens, on the server. This is the authorization code flow with pixie.
```

**ON SCREEN:** `overview.svg`. Point at arrows 4 to 6.

```text
Then the web app calls the API with the access token. The API checks the token and answers. The secret and the tokens never reach the browser.
```

### 4. What is inside a JWT

**ON SCREEN:** The sample payload in the blog.

```text
A J W T has three parts: header, payload and signature. The API checks the signature with Auth zero's public keys. The token is signed, not encrypted, so anyone holding it can read it.
```

**ON SCREEN:** The claims table. Highlight `iss`, `aud`, `exp`, `permissions` as each is named.

```text
Four claims matter. The issuer says who created the token: our Auth zero tenant. The audience says who it is for: our API. The expiry says when it stops working. And permissions says what this user may do.
```

**ON SCREEN:** The `aud` row, zoomed in.

```text
A common mistake: if you forget to ask for the audience at login, Auth zero gives you a token our API cannot read.
```

### 5. Auth0 setup

**ON SCREEN:** Dashboard, API settings: identifier and the two RBAC switches.

```text
The full setup is in the repo. Here is what matters. First, create the API, and give it an identifier. Then turn on Enable R back, and Add Permissions in the Access Token. Without these, the permissions never appear in the token.
```

**ON SCREEN:** Permissions tab, then each role.

```text
Second, add three permissions: read, write and share documents. Third, create three roles. A viewer can read. An editor can read and write. An owner can do all three.
```

**ON SCREEN:** Web application settings (secret hidden), then the three users.

```text
Fourth, create a regular web application, set its callback address, and allow it to get tokens for the API. Then create the three users and give each one a role. The client secret goes into user secrets. It never goes into Git.
```

### 6. The .NET code

Play these clips in order. Web app first (A to C), then the API (D to H).

**ON SCREEN:** Rider solution tree showing `DocShare.Web` and `DocShare.Api`.

```text
That completes the setup in Auth zero. Now let's see the dot net code. We have two projects. First the web app, which logs the user in. Then the API, which checks the token. In each one we add a package, add the settings, and write the code.
```

#### Web app

**ON SCREEN:** **A. Package.** `DocShare.Web.csproj`, highlight `Auth0.AspNetCore.Authentication`.

```text
We start with the web app. It uses one package, the Auth zero authentication library for A S P dot net Core. You add it with the command, dot net add package.
```

**ON SCREEN:** **B. Settings.** `DocShare.Web/appsettings.json`, highlight `Domain`, `ClientId`, `Audience`, then `DocShareApi`.

```text
Next, the settings. The domain is the address of our Auth zero tenant. The client I D identifies this web app. The audience names the API we want to call. And the base address tells the web app where the API is running. There is one more value, the client secret. It is not in this file. We store it with dot net user secrets.
```

**ON SCREEN:** **C. Code.** `DocShare.Web/Program.cs`, highlight `AddAuth0WebAppAuthentication`, then `WithAccessToken`, then the `/call-api` code.

```text
Now the code. We register Auth zero login, and pass it the domain, client I D and client secret. The library handles the redirect, the return, and the session cookie. Then we ask for an access token for our audience. When you click Call API, the web app sends that token to the API.
```

#### API

**ON SCREEN:** **D. Package.** `DocShare.Api.csproj`, highlight `Microsoft.AspNetCore.Authentication.JwtBearer`.

```text
Now the API. It also needs just one package, Microsoft's J W T bearer authentication. It does not need the Auth zero library.
```

**ON SCREEN:** **E. Settings.** `DocShare.Api/appsettings.json`, highlight `Domain` and `Audience`.

```text
The API needs only two settings: the domain and the audience. It has no client I D and no secret, because it never logs anyone in. It only checks tokens.
```

**ON SCREEN:** **F. Validate the token.** `DocShare.Api/Program.cs`, highlight `Authority`, `Audience`, `MapInboundClaims`.

```text
In the code, we set the authority to our domain, and set the audience. Dot net downloads Auth zero's public keys by itself. On every request, it checks the signature, the issuer, the audience and the expiry. If a check fails, the answer is four oh one. We also switch off claim renaming, so the permissions claim keeps its name.
```

**ON SCREEN:** **G. Policies.** The three `AddPolicy` lines.

```text
Next, we turn each permission into a policy. A policy is just a rule. We have three: read, write and share. Each one looks for its value in the permissions claim.
```

**ON SCREEN:** **H. Endpoints.** `UseAuthentication` and `UseAuthorization`, then scroll through the endpoints.

```text
Last, we switch on authentication, and then authorization, in that order. Then we put policies on the endpoints. Health has none, so anyone can call it. Reading documents needs read. Creating needs write. Sharing needs share.
```

### 7. Demo: 200 and 401

**ON SCREEN:** Both projects running.

```text
We have seen the code. Now let's run it, and watch the API make its decisions.
```

**ON SCREEN:** `decision.svg`.

```text
The API asks two questions. Is the token valid? If not, four oh one. Does it carry the permission? If not, four oh three.
```

**ON SCREEN:** Terminal: health call, then documents without a token.

```text
The health endpoint is public, so we get two hundred. Now documents, without a token. Four oh one. The API does not know who we are.
```

**ON SCREEN:** Browser: log in as Alice, show the claims page, click Call API.

```text
In the browser, we log in as Alice. This page shows her claims from the I D token. We click Call API, and get two hundred, with four documents.
```

**ON SCREEN:** Log out, log in as Carol, click Call API.

```text
Now Carol, the viewer. Still two hundred, because viewers can read.
```

**ON SCREEN:** `decision.svg`, highlight the 403 branch. No live call.

```text
What about four oh three? Carol is a viewer, so her token has no share permission. If she tried to share a document, the API would know who she is, and still say no.
```

**ON SCREEN:** `decision.svg` again.

```text
Remember it like this. Four oh one means: I do not know who you are. Four oh three means: I know who you are, and the answer is no.
```

### 8. Limits and wrap-up

**ON SCREEN:** The "What this is not" section.

```text
This is a learning demo. The documents are in memory, and the data is fake. There is also a gap: the API does not check which company you belong to, so Acme and Globex users see the same documents. The repo also has a Docker Compose option.
```

**ON SCREEN:** "Coming next" table, then the series page.

```text
Coming up, as planned: organizations, fine grained rules with Open F G A, and then securing an M C P server. Plans may change. The blog and code are linked below. If this helped, please subscribe. Thanks for watching.
```

---

## Pre-recording checklist

- [ ] Both projects start; `curl.exe https://localhost:7002/health` returns 200 (in PowerShell, plain `curl` is a different command)
- [ ] Alice, Vibha, Carol exist with the right roles
- [ ] Client Secret field hidden; `deploy/.env` not opened on screen
- [ ] Blog and series page are live at the links in the description
- [ ] Demo commands: `curl.exe https://localhost:7002/health` (200) and `curl.exe -i https://localhost:7002/documents` (401)
- [ ] After upload, in the blog post replace `VIDEO_ID` and uncomment the video block
