slac# Så hänger EventPlan ihop – hela flödet

Den här filen förklarar **hur delarna pratar med varandra**, steg för steg.
Läs den uppifrån och ned. Varje del bygger på den förra.

---

## 1. De fyra delarna

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Webbläsaren │ ───► │   Frontend   │ ───► │   Backend    │ ───► │   Databas    │
│   (du)       │ ◄─── │   (React)    │ ◄─── │  (Fastify)   │ ◄─── │  (Postgres)  │
└──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
   klickar             visar saker,          kollar regler,         sparar allt
                       skickar frågor        räknar, svarar
```

Tänk på en restaurang:

| Del | Restaurangen | Mapp |
|---|---|---|
| Frontend | Matsalen och menyn, det gästen ser | `frontend/` |
| Backend | Köket, som tar emot beställningar | `backend/` |
| Databas | Förrådet, där allt sparas | tabellerna skapas i `backend/migrations/` |
| Kubernetes | Restaurangchefen, som ser till att köket är bemannat | `deploy/` |

**Den viktigaste regeln:** varje del pratar bara med sin granne.
Frontend pratar aldrig direkt med databasen. Den måste alltid gå via backend.

---

## 2. Hur frontend och backend pratar: HTTP och JSON

Frontend skickar en **förfrågan**. Backend skickar tillbaka ett **svar**.
Varje förfrågan har två delar:

- **Metod**: vad du vill göra. `GET` betyder "ge mig" och `POST` betyder "skapa/gör".
- **Adress**: vad det gäller, till exempel `/events`.

Svaret är text i formatet **JSON**, som ser ut så här:

```json
{ "id": "abc", "title": "Konsert", "seatsLeft": 12, "isFull": false }
```

Svaret har också en **statuskod** som säger hur det gick:

| Kod | Betyder | Exempel |
|---|---|---|
| 200 / 201 | Det gick bra / något skapades | Bokningen lyckades |
| 400 | Du skickade fel data | Tom titel |
| 401 | Du är inte inloggad | Token saknas |
| 403 | Du är inloggad men får inte | Kund försöker skapa event |
| 404 | Finns inte | Fel event-id |
| 409 | Krock | Fullbokat, eller redan bokat |
| 500 | Något gick sönder i backend | Bugg |

### Alla adresser som finns

| Metod och adress | Vad den gör | Kräver |
|---|---|---|
| `GET /events` | Lista kommande event | – |
| `GET /events/:id` | Visa ett event | – |
| `POST /events` | Skapa event | admin |
| `POST /events/:id/registrations` | Boka plats | inloggning |
| `GET /me/tickets` | Mina biljetter | inloggning |
| `POST /auth/signup` | Skapa konto | – |
| `POST /auth/login` | Logga in | – |
| `GET /auth/me` | Vem är jag? | inloggning |
| `GET /health`, `/ready`, `/metrics` | För driften (Kubernetes, Prometheus) | – |

---

## 3. Vägen genom koden – samma mönster varje gång

Varje förfrågan går igenom **samma lager**, i samma ordning.
Om du förstår det här mönstret förstår du hela appen.

```
FRONTEND                                          BACKEND
─────────                                         ───────
1. Komponent        (knappen du klickar på)
   components/*.tsx
        │
2. Validering       (är datan rimlig?)
   validation.ts
        │
3. Service          (vilken adress ska anropas?)
   services/*.ts
        │
4. http.ts          (skickar själva anropet,
        │            lägger till token)
        │
        └────────── internet ──────────►  5. app.ts          (tar emot, CORS, mäter tid)
                                                  │
                                          6. Route            (vilken adress?)
                                             routes/*.ts
                                                  │
                                          7. Vakt             (inloggad? admin?)
                                             auth/middleware.ts
                                                  │
                                          8. Validering       (dubbelkoll av datan)
                                             validation.ts
                                                  │
                                          9. Service          (logiken + SQL)
                                             services/*.ts
                                                  │
                                         10. db.ts ──► Postgres
                                                  │
        ┌────────── internet ◄────────────────────┘  svaret går samma väg tillbaka
        │
11. Komponenten uppdaterar skärmen
```

**Varför valideras datan två gånger (steg 2 och 8)?**
- Frontend (steg 2) kontrollerar för att du ska få besked **direkt**, utan att vänta på servern.
- Backend (steg 8) kontrollerar för att **man aldrig kan lita på frontend**. Vem som helst kan skicka anrop direkt till API:t och hoppa över frontend helt.

---

## 4. Fyra verkliga flöden, spårade fil för fil

### Flöde A: Du öppnar sidan

```
index.html           den tomma sidan, med en tom <div id="root">
  └► main.tsx        startar React
      └► App.tsx     lägger <AuthProvider> runt allt och ritar <Shell>
          │
          ├► context/AuthContext.tsx
          │     Finns en sparad token? (session.ts → localStorage)
          │       JA  → services/auth.ts me() → GET /auth/me
          │             → backend svarar med din användare → du är inloggad
          │       NEJ → du är utloggad, inget anrop görs
          │
          └► routes/events.tsx
                useEffect körs en gång → load()
                  └► services/events.ts listEvents()
                      └► http.ts request("/events")
                          └► GET /events ─────────────► backend
```

**I backend:**
```
app.ts                      tar emot anropet
  └► routes/events.ts       app.get("/events") – ingen vakt, alla får se
      └► services/events.ts listEvents()
          SQL: SELECT * FROM events WHERE starts_at > now() ORDER BY starts_at
          └► toEventDto()   gör om varje rad: starts_at → startsAt,
                            räknar ut seatsLeft och isFull
  ◄── svar 200 + en lista med event
```

**Tillbaka i frontend:** `routes/events.tsx` sparar listan med `setEvents(...)`.
React ritar då om sidan, och varje event blir ett `EventCard`.

---

### Flöde B: Du skapar ett konto

```
Layout.tsx (Header)     du klickar "Sign up"
  └► App.tsx            setAuthMode("signup") → <AuthPanel> visas
      └► AuthPanel.tsx  du fyller i formuläret och trycker skicka → submit()
          ├► validation.ts parseForm(signupSchema)
          │     fel? → visa felet direkt, STOPP (inget skickas)
          └► AuthContext.tsx signup()
              └► services/auth.ts signup() → http.ts
                  └► POST /auth/signup { name, email, password } ──► backend
```

**I backend:**
```
routes/auth.ts  "/auth/signup"
  ├► validation.ts signupSchema.parse()     e-posten görs om till små bokstäver
  ├► auth/password.ts hashPassword()        "hemligt123" → "scrypt$salt$hash"
  │                                         (lösenordet sparas ALDRIG i klartext)
  ├► services/users.ts createUser()         INSERT INTO users ...
  │      e-posten finns redan? → fel 409 EMAIL_TAKEN
  └► auth/token.ts signToken(user.id)       tillverkar en token (JWT), giltig i 7 dagar
◄── svar 201 { token, user }
```

**Tillbaka i frontend:**
```
AuthContext.tsx startSession()
  ├► session.ts setToken(token)   sparar token i localStorage (överlever omladdning)
  └► setUser(user)                hela appen vet nu att du är inloggad
AuthPanel.tsx onClose()           panelen stängs
```

**Inloggning** (`POST /auth/login`) går till på exakt samma sätt. Skillnaden är att backend jämför lösenordet med `verifyPassword()` i stället för att skapa ett nytt konto.

---

### Flöde C: Du bokar en plats (det viktigaste flödet)

```
EventCard.tsx           du klickar på ett event
  └► routes/events.tsx  setSelectedId(id) → <EventDetailPanel> visas
      └► EventDetailPanel.tsx
            Är du utloggad? → knappen ber dig logga in (onRequestAuth)
            Är du inloggad? → du klickar boka → getTicket()
              └► services/events.ts buyTicket(eventId)
                  └► http.ts  lägger till rubriken  Authorization: Bearer <token>
                      └► POST /events/<id>/registrations ──► backend
```

**I backend:**
```
routes/events.ts  "/events/:id/registrations"   { preHandler: requireUser }
  │
  ├► auth/middleware.ts requireUser()     ← VAKTEN körs FÖRE själva rutten
  │     1. Plocka ut token ur rubriken "Authorization"
  │     2. auth/token.ts verifyToken()    äkta? inte för gammal?
  │     3. services/users.ts findUserById()  finns kontot fortfarande?
  │     → något fel? → 401 UNAUTHORIZED, STOPP
  │     → allt okej → request.user = du
  │
  ├► validation.ts idSchema.parse(id)     är id:t ett giltigt UUID?
  │
  └► services/events.ts register()
        BEGIN                                  ← starta en "transaktion"
        UPDATE events SET seats_taken = seats_taken + 1
          WHERE id = $1 AND seats_taken < capacity
            → 0 rader ändrades? Då är eventet fullt (409) eller finns inte (404)
        INSERT INTO registrations (...)
            → samma e-post på samma event? Databasen säger nej → 409 ALREADY_REGISTERED
        COMMIT                                 ← spara allt
        (vid fel: ROLLBACK = ångra allt)
◄── svar 201 { id, eventId, name, email }
```

**Tillbaka i frontend:**
```
EventDetailPanel.tsx  setGotTicket(true)       visar "du har en biljett"
  └► onRegistered(id)
      └► routes/events.tsx handleRegistered()
          └► services/events.ts withRegistration()  räknar själv: platser +1
                                                    (ingen ny fråga till servern behövs)
```

#### Varför kan två personer inte ta den sista platsen samtidigt?

`UPDATE ... WHERE seats_taken < capacity` är **en enda operation** i databasen.
Om Anna och Bo klickar exakt samtidigt på den sista platsen:

1. Postgres låter Anna gå först. `seats_taken` blir lika med `capacity`.
2. Bos UPDATE hittar då ingen rad som uppfyller `seats_taken < capacity`.
3. Bo får svaret "fullbokat".

Som extra skydd har tabellen dessutom regeln `CHECK (_taken <= capacity)`.
Det här testas i `backend/tests/integration/events.test.ts` ("överbokar inte vid samtidiga bokningar").

---

### Flöde D: Admin skapar ett event

Det fungerar som flöde C, med två skillnader:
- Formuläret finns i `CreateEventPanel.tsx`, och knappen visas bara om `isAdmin` är sant (`AuthContext.tsx`).
- Backend använder vakten `requireAdmin` i stället för `requireUser`. Den kontrollerar också att `role === "admin"`, annars blir svaret **403**.

> Att knappen är dold i frontend är bara bekvämlighet. **Det riktiga skyddet är vakten i backend.**

Admin-kontot skapas inte via sidan. Det skapas av `seed-admin.ts` när migreringarna körs.

---

## 5. Token – hur inloggningen hänger ihop över tid

```
  Logga in ──► backend tillverkar token ──► frontend sparar den i localStorage
                                                    │
     ┌──────────────────────────────────────────────┘
     ▼
  Varje anrop: http.ts lägger automatiskt till "Authorization: Bearer <token>"
     │
     ▼
  Backend: middleware.ts kontrollerar token på varje skyddad adress
     │
     ├─ giltig   → anropet fortsätter
     └─ ogiltig  → 401 → http.ts märker det:
                        1. clearToken()        raderar token
                        2. skickar händelsen "auth:expired"
                        3. AuthContext.tsx hör den → setUser(null) → du blir utloggad
```

**Token är som ett festivalarmband.** Backend kommer inte ihåg vem som är inloggad.
Du visar armbandet varje gång, och backend kontrollerar att det är äkta med hjälp av `JWT_SECRET`.

---

## 6. När något går fel – hur felmeddelandet tar sig till skärmen

```
BACKEND                                     FRONTEND
services/events.ts
  throw new AppError(409, "EVENT_FULL", …)
        │
app.ts setErrorHandler
  gör om felet till: 409 { error: "EVENT_FULL", message: "…" }
        │
        └─────────────────────────────►  http.ts
                                          res.ok är falskt → läser { error }
                                          errors.ts friendlyMessage("EVENT_FULL")
                                            → "This event is sold out"
                                          throw new ApiError(...)
                                                │
                                          EventDetailPanel.tsx catch
                                            setError(errorMessage(err))
                                            → texten visas i en röd ruta
```

Samma kedja används för **alla** fel. Det är därför felkoderna som backend skickar (till exempel `EVENT_FULL` i `backend/src/services/events.ts`) måste stämma överens med listan i `frontend/src/errors.ts`.

---

## 7. Lokalt och i produktion – samma kod, olika vägar

### Lokalt (på din dator)
```
webbläsare ─► localhost:5173 (Vite) ─► /api/events ─► Vite skickar vidare ─► localhost:3000 (backend) ─► Postgres i Docker
```
`vite.config.ts` har en **proxy**. Allt som börjar med `/api` skickas vidare till backend.
Webbläsaren tror då att allt kommer från samma ställe, så CORS behövs inte.

### I produktion (på internet)
```
webbläsare ─► https://cdn.<domän> ─► Ingress (Traefik) ─► frontend-pod (nginx med färdiga filer)
          └─► https://api.<domän> ─► Ingress (Traefik) ─► backend-pod (en av 2–6 st) ─► postgres-pod
```
- Frontend och backend ligger på **olika domäner**. Därför måste backend tillåta frontendens domän. Det kallas **CORS** och ställs in med variabeln `CORS_ORIGIN` i `deploy/k8s/backend.yaml`.
- Frontend vet var backend finns genom `VITE_API_URL`. Värdet **bakas in när frontend byggs**, i `frontend/Dockerfile` och `ci-cd.yml`.
- `http.ts` använder `VITE_API_URL` om den finns, annars `/api`. Det är så samma kod fungerar på båda ställena.

---

## 8. Hur koden kommer ut på internet

```
Du: git push till main
  │
  ▼
.github/workflows/ci-cd.yml  (GitHub Actions)
  │
  ├─ backend-test   ┐
  ├─ frontend-test  ├─ körs samtidigt. Ett enda rött test → STOPP, ingenting driftsätts
  └─ e2e            ┘  (e2e = riktig Chrome mot riktig frontend + backend + Postgres)
  │
  ▼ alla gröna
build-and-deploy
  ├─ bygger backend/Dockerfile   → image  → laddas upp till ghcr.io
  ├─ bygger frontend/Dockerfile  → image  → laddas upp till ghcr.io
  └─ kör deploy/deploy.sh mot servern
        │
        1. Skapar hemligheter (lösenord, JWT_SECRET …) från GitHub Secrets
        2. postgres.yaml       → databasen startar och blir redo
        3. migrate-job.yaml    → kör migrate.ts: nya tabeller + admin-konto
        4. backend.yaml        → nya backend-pods ersätter de gamla en i taget
        5. frontend.yaml       → samma sak för frontend
        6. ingress.yaml        → api./cdn.-adresserna + HTTPS
        7. backup-cronjob.yaml → backup varje natt kl 03 till S3
```

**Varför körs migreringen (steg 3) före ny backend (steg 4)?**
Den nya koden kan behöva en ny tabell eller kolumn. Därför måste databasen uppdateras först.

**Varför märks ingen avbrott när en ny version rullas ut?** Det beror på tre saker i `backend.yaml`:
1. `maxUnavailable: 0`: en gammal pod tas bort först när en ny är redo.
2. `readinessProbe` → `/ready`: en pod får trafik först när den når databasen.
3. `preStop: sleep 5` och SIGTERM-hanteringen i `server.ts`: förfrågningar som redan pågår hinner bli klara.

---

## 9. Medan appen kör – övervakning

```
backend-pod ── /metrics ──► Prometheus (hämtar var 15:e sekund, servicemonitor.yaml)
     │                          │
     └── loggar ──► Alloy ──► Loki
                                │
                          Grafana  ◄── visar allt i en dashboard (grafana-dashboard.yaml)
```

- `app.ts` räknar varje anrop (`http_requests_total`) och mäter hur lång tid det tar (`http_request_duration_seconds`).
- **HPA** i `backend.yaml` tittar på CPU-användningen. Över 60 % startas fler backend-pods, upp till 6.
- `deploy/loadtest/load.js` skickar massor av trafik så att du kan se autoscalingen hända.

---

## 10. Hela kedjan på en bild

```
                         ┌────────────── GitHub ──────────────┐
  git push ─────────────►│ tester → bygg images → deploy.sh   │
                         └──────────────────┬─────────────────┘
                                            ▼
┌──────────────────────────── k3s på VPS:en (namespace eventplan) ───────────────────────────┐
│                                                                                            │
│   Ingress (Traefik, HTTPS)                                                                 │
│     ├── cdn.<domän> ──► frontend-pods (nginx)                                              │
│     └── api.<domän> ──► backend-pods (2–6 st, HPA) ──► postgres (5 GB disk)                │
│                              │                            ▲         │                      │
│                              │ /metrics, loggar           │         └─► backup 03:00 ─► S3 │
│                              ▼                            │                                │
│                       Prometheus / Loki / Grafana   migrate-job (före varje deploy)        │
└────────────────────────────────────────────────────────────────────────────────────────────┘
                                            ▲
                          webbläsaren ──────┘
```

---

## Minneslista

1. **Ett klick** → komponent → validering → service → `http.ts` → backend.
2. **I backend** → `app.ts` → route → vakt (`middleware.ts`) → validering → service → SQL.
3. **Svaret** går samma väg tillbaka, och komponenten ritar om skärmen.
4. **Token** sparas i webbläsaren och skickas med varje anrop. Backend kontrollerar den varje gång.
5. **Fel** blir `AppError` i backend, en statuskod och felkod på vägen, och en vänlig text i frontend.
6. **Push till main** → tester → Docker-images → `deploy.sh` → Kubernetes kör det.
