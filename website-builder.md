---
name: website-builder
description: Guide a beginner through building their own website with Claude, using our team's clean folder structure and mandatory security rules. Use when someone says "build me a website", "new web app", "new page", "add a form/login/API", or is new to coding and wants to make a site safely.
---

# Website Builder (Beginner Guide + Security Rules)

For newcomers building a website with Claude. Follow the steps in order. Every project must pass the **Security Gate** (Section 5) before it is shared or deployed.

> Detailed security checklist: [security-checklist.md](security-checklist.md)

---

## 0. Rules for Claude when using this skill

1. **Ask before building.** Confirm: what the site is for, who uses it, whether people log in, whether it stores personal data. Don't guess.
2. **Explain in plain language.** The user is a beginner. One short sentence of "why" per step. No jargon without a definition.
3. **Small steps.** Build one page or feature at a time, run it, show the result, then continue.
4. **Never put secrets in code.** No API keys, passwords, or tokens in source files, chat messages, or commits. Use `.env` (see Section 4).
5. **Never skip the Security Gate.** If the user says "just ship it", run the gate anyway and report what failed.
6. **Use the default stack** (Section 2) unless the user has a reason to differ.
7. **Don't run destructive commands** (`rm -rf`, `git push --force`, dropping databases) without explicit confirmation.
8. **Before deploying or pushing**, tell the user what will become public.

---

## 1. Before you start (user checklist)

- [ ] I know what the site does in one sentence.
- [ ] I have Node.js 20+ installed (`node -v`) and Git (`git -v`).
- [ ] I have a GitHub account (private repo by default).
- [ ] I know what data I will collect (none / email / phone / payments / photos).
- [ ] I will NOT paste passwords or API keys into chat with Claude.

Good first prompt to Claude:

> "I want to build a website for [purpose]. Visitors can [actions]. It [does / does not] need login. Use the website-builder skill."

---

## 2. Default stack (matches the team's own projects — adjust if this company already has one)

| Layer | Choice | Why |
|---|---|---|
| Framework | React + TypeScript + Vite | Type errors are caught early |
| Styling | Tailwind CSS | No separate CSS files to manage |
| Login | Clerk (or LINE LIFF for LINE apps) | Never build your own password system |
| Hosting (frontend) | Vercel | Free tier, HTTPS automatic |
| Backend (if needed) | This company's existing API, if they have one | Don't create a second backend without asking the team |
| Tests | Vitest + Testing Library | Same as existing repos |

**Static site with no login or data?** Plain Vite + React is enough. No backend needed.

---

## 3. Clean folder structure

```
my-site/
├── public/                 # Static files served as-is (favicon, robots.txt, images)
├── src/
│   ├── main.tsx            # App entry point. Keep tiny.
│   ├── App.tsx             # Routes only. No business logic.
│   ├── index.css           # Tailwind import + global styles
│   ├── pages/              # One file per screen: Home.tsx, Contact.tsx
│   ├── components/         # Reusable UI pieces: Button.tsx, Navbar.tsx
│   ├── lib/                # Helpers: api.ts (fetch wrapper), validate.ts, format.ts
│   ├── hooks/              # Custom React hooks: useMe.ts
│   ├── types/              # Shared TypeScript types
│   └── test/               # Test setup
├── .env.example            # Names of required variables, NO real values (committed)
├── .env.local              # Real values (NEVER committed)
├── .gitignore
├── package.json
├── tsconfig.json
├── vite.config.ts
├── vercel.json             # Security headers + routing (see Section 6)
└── README.md               # How to run, how to deploy
```

### Naming and size rules

- Components: `PascalCase.tsx` (`ContactForm.tsx`). Everything else: `camelCase.ts`.
- One component per file. Test next to it: `ContactForm.test.tsx`.
- A file over ~300 lines is a sign to split it.
- Pages assemble components; components don't fetch data on their own if a page can pass it down.
- All network calls go through `src/lib/api.ts`, never scattered `fetch()` calls in components.
- No dead code, commented-out blocks, or unused files. Delete them (Git remembers).
- No `any` in TypeScript unless commented with why.

---

## 4. Secrets and environment variables

| Rule | Detail |
|---|---|
| Real values go in `.env.local` | Listed in `.gitignore` before the first commit |
| `.env.example` lists names only | e.g. `VITE_API_URL=` and `VITE_CLERK_PUBLISHABLE_KEY=` |
| `VITE_` variables are PUBLIC | Anything starting with `VITE_` is shipped to every visitor's browser. Only put publishable keys and URLs there |
| Secret keys never go in the frontend | Stripe secret keys, database URLs, LLM API keys, and signing secrets belong in the backend only |
| On Vercel/Railway | Set variables in the dashboard, not in files |
| If a secret leaks | Treat it as stolen: rotate it immediately, then remove it from the code. Deleting the commit is not enough |

First commands for any new project:

```bash
git init
printf "node_modules\ndist\n.env\n.env.*\n!.env.example\n.DS_Store\n" > .gitignore
git add .gitignore && git commit -m "chore: add gitignore"
```

---

## 5. Security Gate (must pass before sharing or deploying)

Ask Claude: **"Run the security gate for this project."** Claude checks each item and reports pass/fail with file references.

### A. Secrets
- [ ] No keys, tokens, passwords, or connection strings in any source file (search the repo for `sk_`, `secret`, `password`, `token`, `Bearer `).
- [ ] `.env*` ignored by Git except `.env.example`.
- [ ] Only publishable values use the `VITE_` prefix.

### B. Input and output
- [ ] Every form field is validated (type, length, format) in the browser **and** again on the server. Browser checks are for convenience only; attackers skip them.
- [ ] No `dangerouslySetInnerHTML`, `innerHTML`, or `eval`. If unavoidable, sanitize with DOMPurify and get a review.
- [ ] User-supplied URLs are checked to start with `https://` before being used in `href` or `src` (blocks `javascript:` links).
- [ ] File uploads: allowed types and max size enforced on the server; files go to storage (e.g. presigned upload), never executed.

### C. Authentication and access
- [ ] Login uses a provider (Clerk / LIFF). No homemade password storage.
- [ ] Hiding a button is NOT security. Every protected API route checks the user's token and role on the server.
- [ ] Admin pages are wrapped in a role check, and the backend enforces it too.
- [ ] Tokens are never put in URLs or logged.

### D. Network
- [ ] Site served over HTTPS only (automatic on Vercel).
- [ ] API CORS allows only our own domains, not `*`.
- [ ] Security headers set in `vercel.json` (Section 6).
- [ ] Rate limiting on login, contact forms, and any endpoint that sends email or messages.

### E. Dependencies
- [ ] `npm audit` shows no high or critical issues (or each is documented).
- [ ] `package-lock.json` is committed.
- [ ] Only well-known packages. Check weekly downloads and the maintainer before installing something new. Beware typo-squatted names.
- [ ] No packages added "just to try" and then left in.

### F. Data and privacy
- [ ] Collect only what you need. Don't store national ID, card numbers, or passwords yourself.
- [ ] Personal data (phone, email, LINE ID) is never written to logs or `console.log`.
- [ ] Error messages shown to users don't reveal stack traces, SQL, or file paths.
- [ ] If the site collects personal data from people in Thailand, there is a privacy notice (PDPA). Ask the team lead.

### G. Before deploy
- [ ] `npm run build` succeeds with no TypeScript errors.
- [ ] `npm test` passes.
- [ ] Repo is **private** unless it is meant to be public and has been reviewed.
- [ ] No `console.log` of sensitive values and no leftover debug or test routes.

Full explanations and fixes: [security-checklist.md](security-checklist.md).

---

## 6. Baseline `vercel.json` (security headers + SPA routing)

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=()" },
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains" }
      ]
    }
  ]
}
```

Adjust `Permissions-Policy` if the site needs camera or location (for example photo uploads). If the site is embedded in LINE (LIFF), `X-Frame-Options: DENY` may need to change. Ask the team. Add a `Content-Security-Policy` once the list of third-party scripts is known (Clerk, LIFF SDK, analytics).

---

## 7. Step-by-step build flow

1. **Plan.** Claude lists the pages and data needed. The user approves.
2. **Scaffold.** `npm create vite@latest my-site -- --template react-ts`, then add Tailwind, then create the folders from Section 3.
3. **Git + secrets setup.** Section 4 commands first, before writing any code.
4. **Build layout.** Navbar, footer, and page shell. Run `npm run dev` and look at it.
5. **Build pages one by one.** After each: run, view, commit.
6. **Add data/forms.** Go through `src/lib/api.ts`, with validation (Section 5B).
7. **Add login (if needed).** Use Clerk or LIFF. Protect routes on the backend too.
8. **Test.** Add tests for forms and key logic. `npm test`.
9. **Security Gate.** Section 5. Fix everything that fails.
10. **Deploy.** Push to a private GitHub repo, import into Vercel, set env vars in the dashboard, check the live site.
11. **After launch.** Run `npm audit` monthly. Rotate keys when someone leaves the team.

### Commit habit
Commit after every working step. Message format: `type: short description`, where type is `feat`, `fix`, `chore`, `docs`, or `test`. Example: `feat: add contact form with validation`.

---

## 8. Prompts newbies can copy

| Goal | Prompt |
|---|---|
| Start | "Use the website-builder skill. I want a [type] site for [purpose]. Ask me questions first." |
| New page | "Add a [name] page following our folder structure. Show me before committing." |
| Form | "Add a contact form with validation on both browser and server. Don't store anything sensitive." |
| Login | "Add login with Clerk and protect the /admin page. Make the backend check the role too." |
| Review | "Run the security gate and list everything that fails with file names." |
| Cleanup | "Find unused files, dead code, and files over 300 lines, and propose a cleanup. Don't delete anything yet." |
| Explain | "Explain what you just did in simple words, as if I'm new to coding." |

---

## 9. Never do this

- Never paste real API keys or passwords into the chat with Claude.
- Never commit `.env` files.
- Never disable security warnings, linters, or TypeScript errors just to make something work.
- Never use `*` for CORS or `--force` pushes on shared branches.
- Never trust data from the browser. Re-check it on the server.
- Never deploy on a Friday evening without running the gate. 🙂
- Never keep a leaked secret "because nobody saw it". Rotate it.

If you are unsure, ask Claude to explain the risk, or ask a team lead before proceeding.
