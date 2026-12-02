# Workly – Företagsplattform

En komplett intern företagsplattform med chatt, kalender, bokningar, uppgifter och mer.
Byggs med HTML/JS + Supabase Free + GitHub Pages. Ingen serverhantering behövs.

---

## Vad ingår

| Funktion | Status |
|---|---|
| Inloggning / registrering | ✅ Supabase Auth |
| Företagsregistrering | ✅ Automatisk via trigger |
| Oversikt / Dashboard | ✅ Live data |
| Chatt (DM + grupp) | ✅ Realtid via Supabase |
| Team & medarbetare | ✅ |
| Kalender (månad/vecka/dag) | ✅ |
| Möten (skapa/redigera/ta bort) | ✅ |
| Bokningssystem | ✅ Dubbelbokningsskydd |
| Kontakter | ✅ |
| Filer | ✅ Supabase Storage |
| Uppgifter | ✅ Filter + tilldelning |
| Notiser (in-app) | ✅ Realtid |
| E-postnotiser | ⚙️ Kräver SMTP-konfiguration |
| Row Level Security | ✅ Alla tabeller |

---

## Steg 1 – Skapa Supabase-projekt

1. Gå till [https://supabase.com](https://supabase.com) och logga in.
2. Klicka **New project**.
3. Välj ett namn (t.ex. `workly`) och ett starkt databaslösenord. Spara lösenordet säkert.
4. Välj region närmast dina användare (t.ex. `eu-west-1`).
5. Vänta ~2 minuter tills projektet är klart.

---

## Steg 2 – Kör SQL-migrationen

1. I Supabase Dashboard, gå till **SQL Editor**.
2. Öppna filen `supabase.sql` i din editor.
3. Kopiera **hela innehållet** och klistra in i SQL Editor.
4. Klicka **Run** (▶). Vänta tills det är klart utan fel.

> **OBS:** Om du får "type already exists"-fel kör du koden en gång till – det är säkert.

---

## Steg 3 – Hämta API-nycklar

1. I Supabase Dashboard, gå till **Project Settings → API**.
2. Kopiera:
   - **Project URL** (ser ut som `https://abcdef.supabase.co`)
   - **anon public** (en lång JWT-sträng)

---

## Steg 4 – Konfigurera index.html

Öppna `index.html` i en textredigerare och ersätt rad 2–3 i `<script>`-blocket:

```javascript
const SUPABASE_URL = 'https://DITT-PROJEKT-ID.supabase.co';  // ← din URL
const SUPABASE_ANON_KEY = 'DIN-ANON-KEY';                     // ← din anon-nyckel
```

Spara filen.

---

## Steg 5 – Konfigurera autentisering

1. I Supabase Dashboard, gå till **Authentication → Settings**.
2. Under **Site URL**, ange din GitHub Pages-URL (t.ex. `https://dittanvändarnamn.github.io/workly`).
   Under lokal testning: `http://localhost` eller `http://127.0.0.1:5500`.
3. Under **Redirect URLs**, lägg till samma URL.
4. **Email Confirmations**: Under utveckling kan du stänga av e-postbekräftelse för enklare testning
   (Authentication → Settings → Disable email confirmations).
   Aktivera igen i produktion.

---

## Steg 6 – Skapa Storage Bucket

1. I Supabase Dashboard, gå till **Storage → New bucket**.
2. Namnge bucket: `workly-files`
3. Sätt till **Private** (inte public).
4. Klicka **Create bucket**.
5. Gå till **Policies** för bucketen och lägg till:
   - **Policy**: Allow authenticated users
   - **Operations**: SELECT, INSERT, DELETE
   - **Policy expression**: `(auth.uid() is not null)`

---

## Steg 7 – Konfigurera Realtime

1. I Supabase Dashboard, gå till **Database → Replication**.
2. Under **Tables**, aktivera realtid för:
   - `messages`
   - `notifications`
   - `meetings`
   - `bookings`
   - `tasks`

---

## Steg 8 – Publicera på GitHub Pages

```bash
# 1. Skapa ett nytt GitHub-repo (t.ex. "workly")
#    Gör det Public om du inte har GitHub Pro för private Pages

# 2. Ladda upp filen
git init
git add index.html
git commit -m "Workly initial deploy"
git branch -M main
git remote add origin https://github.com/DITTANVÄNDARNAMN/workly.git
git push -u origin main

# 3. I GitHub: Settings → Pages
#    Source: Deploy from a branch → main → / (root)
#    Spara
```

Din app finns nu på: `https://DITTANVÄNDARNAMN.github.io/workly`

Kom ihåg att lägga till denna URL i Supabase Auth → Redirect URLs.

---

## Steg 9 – Registrera första kontot

1. Öppna din GitHub Pages URL.
2. Klicka **Skapa konto**.
3. Fyll i namn, **företagsnamn** (skapar ett nytt workspace), e-post och lösenord.
4. Om e-postbekräftelse är aktiverad: kolla inkorgen och klicka länken.
5. Logga in – du är nu ägare (Owner) av ditt workspace.

---

## Steg 10 – Bjud in medarbetare

**Alternativ A: Manuell registrering (enklast)**
- Medarbetaren skapar ett konto med **samma e-postdomän**.
- Du går till **Team → Medarbetare** och bjuder in via e-post.
- Medarbetaren tilldelas ditt company_id manuellt tills du konfigurerat e-postflödet.

**Alternativ B: Supabase Magic Link (via API)**
- Konfigurera SMTP nedan för att skicka inbjudningslänkar via e-post.

---

## E-postkonfiguration (valfritt)

Workly stöder e-postnotiser via Supabase:

1. I Supabase Dashboard, gå till **Authentication → SMTP Settings**.
2. Aktivera **Custom SMTP**.
3. Fyll i uppgifterna för din e-postleverantör:

| Leverantör | Gratis plan | SMTP Host |
|---|---|---|
| Resend | 100 e-post/dag | smtp.resend.com |
| Brevo (Sendinblue) | 300 e-post/dag | smtp-relay.brevo.com |
| Mailersend | 100 e-post/dag | smtp.mailersend.net |

Rekommendation: **Resend** – enklast att konfigurera med Supabase.

---

## Demo-data (valfritt)

För att fylla din workspace med exempeldata:

1. Logga in och gå till Supabase SQL Editor.
2. Hämta ditt `user_id` och `company_id`:
   ```sql
   select id from auth.users order by created_at limit 1;
   select id from companies order by created_at limit 1;
   ```
3. Öppna `supabase.sql`, hitta `DO $$`-blocket längst ner.
4. Ta bort `/*` och `*/` runt blocket.
5. Ersätt `'DITT-COMPANY-ID'` och `'DIN-USER-ID'` med riktiga UUID:n.
6. Kör blocket i SQL Editor.

---

## Miljövariabler / hemligheter

| Variabel | Var den finns | Används |
|---|---|---|
| `SUPABASE_URL` | index.html rad ~2 | Supabase Project URL |
| `SUPABASE_ANON_KEY` | index.html rad ~3 | Supabase anon/public key |

> **Säkerhet:** `anon key` är säker att exponera i frontend – den styrs av Row Level Security (RLS).
> Dela **aldrig** din `service_role` key i frontend.

---

## Lokal testning

```bash
# Alternativ 1: VSCode Live Server-extension
# Öppna index.html → högerklicka → Open with Live Server

# Alternativ 2: Python
python3 -m http.server 8000
# Öppna http://localhost:8000

# Alternativ 3: Node
npx serve .
```

---

## Felsökning

| Problem | Lösning |
|---|---|
| "Konfiguration saknas" | Ersätt URL och anon key i index.html |
| Kan inte logga in | Kontrollera att Site URL stämmer i Supabase Auth |
| Filer laddas inte upp | Kontrollera att storage bucket "workly-files" finns och har rätt policies |
| Realtid fungerar inte | Aktivera realtid för tabellerna i Database → Replication |
| RLS-fel i konsolen | Kontrollera att du är inloggad och att profilen är skapad korrekt |

---

## Arkitektur

```
index.html          ← Hela frontenden (HTML + CSS + JS)
supabase.sql        ← Databas, RLS-policies och triggers
README.md           ← Den här filen
```

**Databas (Supabase/PostgreSQL):**
- 15 tabeller med full RLS
- Automatisk profilskapning vid registrering via trigger
- Notiser via databastriggrar
- Realtid via Supabase Realtime

**Hosting:**
- Frontend: GitHub Pages (gratis)
- Backend: Supabase Free (500 MB databas, 1 GB storage, 50 000 aktiva användare/mån)

---

*Workly – byggt med ♥ och Supabase*
