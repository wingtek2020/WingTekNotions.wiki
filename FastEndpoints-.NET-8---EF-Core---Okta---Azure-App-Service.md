# FastEndpoints .NET 8 + EF Core + Okta + Azure App Service — Weekend Checklist

> Goal: Ship a **.NET 8 (LTS)** FastEndpoints API with EF Core + JWT (Okta) locally, then deploy to **Azure App Service Free (F1)**. (.NET 10 can wait until GA.)

---

## 0) Prereqs (install/prepare)
- [ ] **.NET 8 SDK** installed (`dotnet --info` shows 8.x)
- [ ] **SQL Server** (Express/Developer) or a local container
- [ ] **Editor** (VS 2022 or VS Code + C# Dev Kit)
- [ ] **Azure** subscription (free tier ok), create a **Resource Group**
- [ ] **Okta Developer** account & OIDC App (Auth Code + PKCE)
- [ ] Postman/HTTPie for quick tests

**Definition of Done**: You can sign in to Azure Portal; you have Okta *Issuer* and *Client ID* ready.

---

## 1) Create the project
- [ ] New folder `Notions.Api` and initialize:
  ```bash
  dotnet new web -n Notions.Api
  cd Notions.Api
  ```
- [ ] Add packages:
  ```bash
  dotnet add package FastEndpoints
  dotnet add package FastEndpoints.Swagger
  dotnet add package Microsoft.EntityFrameworkCore.SqlServer
  dotnet add package Microsoft.EntityFrameworkCore.Tools
  ```

**Definition of Done**: `dotnet run` starts a basic web host.

---

## 2) Wire FastEndpoints + Swagger
- [ ] Edit `Program.cs` to add:
  - `AddFastEndpoints()` / `UseFastEndpoints()`
  - `SwaggerDocument()` / `UseSwaggerGen()`
- [ ] Add a **Hello** endpoint (POST) to confirm pipeline
- [ ] Run and open `/swagger`

**Definition of Done**: You can call Hello from Swagger UI and get 200 OK.

---

## 3) Add EF Core + SQL Server
- [ ] Create `NotionsDbContext` and entities:
  - `UserProfile (Id, Subject, DisplayName?)`
  - `Needle (UserProfileId, Type, Size, Length?, HasNeedle, Notes?)`
  - `Yarn (...)`
  - `Inspiration (...)`
- [ ] `appsettings.json` → ConnectionStrings: `NotionsDb`
- [ ] Register DbContext in `Program.cs`: `o.UseSqlServer(...)`
- [ ] Migrate DB:
  ```bash
  dotnet ef migrations add InitialCreate
  dotnet ef database update
  ```

**Definition of Done**: Tables are created in your local SQL instance.

---

## 4) Add Okta JWT validation
- [ ] In `Program.cs`: `AddAuthentication().AddJwtBearer(...)` with your **Issuer** and **Audience**
- [ ] Add `UseAuthentication()` / `UseAuthorization()` middlewares
- [ ] Protect an endpoint (no `AllowAnonymous()`); call with/without token to verify 401/200

**Definition of Done**: Protected route rejects no-token calls and accepts valid Okta tokens.

---

## 5) First real endpoints
- [ ] `POST /me/ensure-profile`: create/load `UserProfile` using JWT `sub`
- [ ] `GET/POST /needles`: minimal CRUD scoped to current user
- [ ] (Optional) `POST /ai/recommend`: **proxy** to your Python FastAPI LLM service

**Definition of Done**: You can create a profile and add/list needles via Swagger/Postman.

---

## 6) CORS for mobile dev
- [ ] Add a CORS policy allowing your device origin/headers/methods
- [ ] Enable policy before `UseFastEndpoints()`

**Definition of Done**: Your Expo app can call the API from your LAN IP without CORS failures.

---

## 7) Deploy to Azure App Service (Free F1)
- [ ] In Azure Portal: create **App Service plan (F1)** + **Web App**
- [ ] App Settings → add ConnectionStrings + Okta config
- [ ] Publish from VS **or** add a basic CI/CD pipeline (GitHub/Azure DevOps)
- [ ] Browse `https://<app-name>.azurewebsites.net/swagger`

**Definition of Done**: Swagger loads over HTTPS in Azure and endpoints respond.

---

## 8) (Optional) Azure DevOps CI/CD
- [ ] Create project + repo, push your API
- [ ] Pipeline: restore → build → test → publish → deploy to App Service
- [ ] Use a hands-on course while wiring this (see below)

**Definition of Done**: A push to `main` redeploys your Web App automatically.

---

## 9) Courses to follow along (hands-on)
- [ ] **Azure DevOps Crash Course – Build CI/CD Release Pipelines** (Udemy) → for App Service deployment
- [ ] **ASP.NET Core Minimal APIs + EF Core** (Udemy) → concepts map 1:1 to FastEndpoints
- [ ] **FastAPI (YouTube/Udemy)** → for your `/ai/recommend` microservice

> Tip: Keep **FastEndpoints official docs** open while following a Minimal APIs course—the patterns are similar but syntax differs.

---

## 10) Quick smoke tests (local & Azure)
- [ ] `/swagger` loads
- [ ] `POST /api/hello` returns 200
- [ ] Protected route returns 401 w/o token, 200 with valid token
- [ ] `/needles` CRUD works with your DB
- [ ] `/ai/recommend` proxy returns JSON from FastAPI

**Done = ✅ You’re production‑ready enough for your mobile integration.**

---

### Notes
- Stick with **.NET 8 (LTS)** today; evaluate **.NET 10** after GA.
- Keep LLM inference in Python (FastAPI). Call it from the .NET API via `HttpClient`.
- Start small on schema; evolve with migrations.
