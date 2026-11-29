# Episode 1 video script: AuthN vs AuthZ, Auth0 + .NET

Target length: about 9 minutes (1030 spoken words is about 8 minutes at 130 words per minute; the rest is screen demo). Adjust chapter times after editing.
Rules: never show the client secret on screen. Use `alice@acme.test`, `vibha@acme.test`, `carol@globex.test` only.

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

Chapters:
0:00 What we build
0:45 AuthN vs AuthZ
1:50 The login flow
3:00 What is inside a JWT
4:00 Auth0 setup
5:15 The .NET code
6:30 Demo: 401, 200, 403
8:15 Limits
8:35 Wrap-up

All data is fake. Never commit your client secret.

Tags: auth0, dotnet, jwt, oauth, oidc, authentication, authorization, aspnetcore

## Pinned comment

Code and setup steps are in the GitHub repo (docs/ep1). Stuck on the Auth0 dashboard? Tell me the step and the error message. Never paste your client secret.

---

## Transcript

Format: **[time] ON SCREEN** then the spoken text.

### 0:00 What we build

**ON SCREEN:** Hero image, then `overview.svg`.

Hi, I'm Parag. This is episode one of my series on Auth0 and .NET.

We use a sample app called DocShare, a pretend document-sharing system for two made-up companies, Acme and Globex. You are the developer. You run it on your own machine and play its users: Alice the owner, Vibha the editor and Carol the viewer.

The documents are four samples already in the code. You do not create or upload any.

Today we build the foundation. A user logs in with Auth0. Auth0 gives us a token. A .NET API reads that token and decides: yes, no, or who are you?

You need a free Auth0 account, the .NET 10 SDK (LTS) and basic OAuth. I built this with .NET 10, the long-term support release. Why Auth0? It handles the login page, passwords and token signing, so our app never stores a password.

### 0:45 AuthN vs AuthZ

**ON SCREEN:** The AuthN vs AuthZ table from the blog.

Two words get mixed up all the time. Authentication asks: who are you? Authorization asks: what may you do?

Authentication is OpenID Connect. It gives the app an ID token about the user.

Authorization is OAuth 2.0. It gives the API an access token that says what the caller may do.

In DocShare, Carol logging in is authentication. Carol being allowed to read but not share is authorization.

One rule to remember: the web app reads the ID token. The API only ever reads the access token.

### 1:50 The login flow

**ON SCREEN:** The "Who is who" table from the blog, then `overview.svg`, arrows 1 to 6 one by one.

Four players. The user. The client, which is our web app. The authorization server, which is Auth0. And the resource server, which is our API.

Here is the flow. You open the web app and click Login. The web app sends you to Auth0. You sign in there. Notice the API never sees your password, and neither does our web app.

This is the Authorization Code flow with PKCE. Auth0 sends you back with a short-lived code. The web app swaps the code for tokens, on the server, using its client secret. That is why we use a regular web application: the secret and the tokens never reach the browser.

Then the web app calls the API with the access token as a Bearer token. The API checks it and answers 200, 401 or 403.

### 3:00 What is inside a JWT

**ON SCREEN:** The sample payload from the blog (the web app does not display the access token).

A JWT has three parts: header, payload, signature. The API checks the signature using Auth0's public keys. If it is valid, the API trusts the payload. The token is signed, not encrypted, so anyone holding it can read it.

Four claims matter. `iss` is who issued it: our tenant. `aud` is who it is for: our API, `https://docshare-api`. `exp` is when it expires. And `permissions` is what this user may do.

If the audience is wrong, the API refuses the token. If you forget to ask for the audience at login, Auth0 gives you an opaque token with no dots, and the API cannot read it. Remember this one, it is the most common mistake.

### 4:00 Auth0 setup

**ON SCREEN:** Auth0 dashboard, quick cuts. Blur the Client Secret field.

Setup is eight small steps, and they are all in the repo. Here are the four that matter.

First, create the API with the identifier `https://docshare-api`. Turn on Enable RBAC and Add Permissions in the Access Token. Without these, the permissions claim never appears.

Second, add three permissions: read, write and share documents.

Third, create three roles. Viewer can read. Editor can read and write. Owner can do all three.

Fourth, create a regular web application, set the callback to `https://localhost:7001/callback`, and authorize it to get tokens for the API. Then create three fake users: Alice the owner, Vibha the editor, Carol the viewer.

The client secret goes into dotnet user-secrets. It never goes into Git.

### 5:15 The .NET code

**ON SCREEN:** Rider, `DocShare.Web/Program.cs` (login block), then `DocShare.Api/Program.cs`. Zoom on each block as it is mentioned.

Four ideas.

One, in the web app: log in with Auth0 and ask for our API's audience. Without the audience, the access token is not one our API can read.

Two, in the API: validate the JWT. We set the Authority to our tenant and the Audience to our API. .NET downloads the signing keys by itself. And we turn off claim mapping, so `permissions` stays `permissions`.

Three: turn each permission into a policy. A policy is just a rule: this claim must be present.

Four: put the policy on the endpoint. The share endpoint requires the share permission. That is the whole authorization logic.

One detail: UseAuthentication must come before UseAuthorization. First who are you, then what may you do.

### 6:30 Demo: 401, 200, 403

**ON SCREEN:** `decision.svg` from the blog, then a terminal with `curl.exe`, then the browser at `https://localhost:7001`.

The API asks two questions. Is the token valid? If not, 401. Does it carry the permission? If not, 403.

Both projects are running. Let's test.

Health endpoint, no token. 200. It is public.

Documents endpoint, no token. 401. The API does not know who we are.

Now in the browser. Log in as Alice. We land on the profile page and see her claims. Click Call API. 200, and four fake documents.

Log out, and log in as Carol, the viewer. Call API. Still 200, because viewers have read permission.

Now the important one: 403. The web app only calls the read endpoint, so for this I use a token from the Auth0 Test tab. It is a machine token with no permissions granted. I call the documents endpoint with it. 403. The API knows who the caller is, and the answer is no.

Carol's share request works the same way. She is a viewer, her token has no share permission, so the share endpoint answers 403. Owners like Alice have it, so they get 200. Our web app does not call share, so I am not showing that one live.

So: 401 means I do not know who you are. 403 means I know who you are, and no.

### 8:15 Limits

**ON SCREEN:** The "What this is not" section of the blog.

There is also a Docker Compose option in the repo.

This is a learning demo. Documents are in memory, the data is fake, and the certificate is a local dev one.

And there is a gap. The API knows what a user may do, but not which company they belong to. Alice from Acme and Carol from Globex can still see the same documents.

### 8:35 Wrap-up

**ON SCREEN:** The series page, then the repo's `docs/ep1` page.

That is the foundation: log in, get a token, and let the API decide from its permissions.

Coming up, as planned: organizations, fine-grained rules with OpenFGA, then securing an MCP server, acting on behalf of the user, and human approval. Plans may change.

Code and setup steps are linked below. If this helped, please subscribe. Thanks for watching.

---

## Pre-recording checklist

- [ ] Both projects start; `curl.exe https://localhost:7002/health` returns 200 (in PowerShell, plain `curl` is a different command)
- [ ] Alice, Vibha, Carol exist with the right roles
- [ ] Client Secret field blurred or hidden; `deploy/.env` not opened on screen
- [ ] 403 demo ready: copy the sample token from Auth0 → APIs → DocShare API → Test (no permissions granted), then `curl.exe -i -H "Authorization: Bearer <token>" https://localhost:7002/documents` (expect 403). Do not show the token's full text on screen.
- [ ] Rehearse the 403 call with the real Auth0 token. The API's 200/401/403 rules passed a local test with self-signed tokens, but the Test tab token has not been tried. If the Test tab asks you to authorize the application, grant it no permissions
- [ ] Blog and series page are live at the links in the description
- [ ] Optional: to demo Carol's share 403 live, you would need her token, which the web app does not expose yet
- [ ] After upload, in the blog post replace `VIDEO_ID` and uncomment the video block
