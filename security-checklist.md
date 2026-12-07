# Security Checklist: Explained for Beginners

Companion to [SKILL.md](SKILL.md). Each item says **what the risk is**, **how to check**, and **how to fix**.

---

## 1. Leaked secrets

**Risk:** Someone finds an API key in your code or Git history and runs up your bill, reads your data, or sends messages as you.

**Check**
```bash
git grep -n -i -E "sk_live|sk_test|secret|password|api[_-]?key|token|BEGIN (RSA|PRIVATE)" -- . ':!package-lock.json'
git log -p --all -S"sk_" | head   # look in history too
```

**Fix**
- Move the value to `.env.local` and read it with `import.meta.env.VITE_...` (publishable only) or on the backend.
- If it was ever committed, **rotate the key** at the provider, then remove it from the code.
- Add `.env*` (except `.env.example`) to `.gitignore`.

---

## 2. Cross-site scripting (XSS)

**Risk:** An attacker types `<script>…</script>` into a form or URL, and your page runs it in other users' browsers, stealing their login.

**Check**
```bash
git grep -n -E "dangerouslySetInnerHTML|innerHTML|eval\(|new Function\(" src
```

**Fix**
- Render text the normal React way: `{value}`. React escapes it automatically.
- If you must render HTML, sanitize with DOMPurify first.
- Validate URLs before use:
```ts
export function safeUrl(input: string): string | null {
  try {
    const u = new URL(input);
    return u.protocol === "https:" ? u.toString() : null;
  } catch {
    return null;
  }
}
```

---

## 3. Trusting the browser

**Risk:** Validation in React can be bypassed with a single `curl` command. If only the browser checks, attackers send anything they want.

**Fix:** validate in both places.

Browser (friendly errors):
```ts
const phoneOk = /^0\d{8,9}$/.test(phone);
```
Server (the real protection): check type, length, allowed values, and who is asking. Reject by default.

**Rule of thumb:** *the browser is for the user's convenience, the server is for security.*

---

## 4. Broken access control

**Risk:** A normal user opens `/admin` or calls `GET /api/users/123` and sees someone else's data.

**Check**
- Pick every route or API that returns private data. Open it logged out. Open it as a normal user. It must fail.
- Try changing an ID in the URL to another user's ID. It must fail.

**Fix**
- Backend verifies the token on **every** request and checks role and ownership.
- Frontend role guards (like `RequireAdmin`) are only for UX. They hide things, they don't protect them.

---

## 5. Authentication done wrong

**Risk:** Homemade login = homemade bugs.

**Fix**
- Use Clerk (web dashboards) or LINE LIFF id_token (inside LINE).
- Never store passwords yourself.
- Never put tokens in URLs, `localStorage` for long-lived secrets, or logs.
- Backend verifies the token's signature, expiry, and audience.

---

## 6. CORS too open

**Risk:** `Access-Control-Allow-Origin: *` lets any website call your API from a visitor's browser.

**Fix:** allow-list only your own domains (e.g. your Vercel domain and `localhost` in dev). Never `*` on an API that uses login.

---

## 7. Missing security headers

**Risk:** Clickjacking (your site hidden in an iframe), MIME sniffing, downgrade attacks.

**Fix:** use the headers in SKILL.md Section 6. Test your live URL at securityheaders.com.

**LIFF note:** LINE opens your site in its own browser view. If something breaks after adding `X-Frame-Options`, ask the team before removing it.

---

## 8. Vulnerable dependencies

**Risk:** A package you installed (or one *it* installed) has a known hole.

**Check**
```bash
npm audit
npm outdated
```

**Fix**
- `npm audit fix` for safe updates. Read what a `--force` fix changes before accepting it.
- Before installing a new package: is it popular, maintained, and spelled correctly? (`reakt` ≠ `react`)
- Remove packages you no longer use: `npm uninstall <name>`.

---

## 9. File uploads

**Risk:** Someone uploads a huge file, a script disguised as an image, or a file that fills your storage.

**Fix**
- Server decides allowed types (`image/jpeg`, `image/png`, `video/mp4`) and max size.
- Use short-lived presigned upload URLs (our backend already does this for B2). Files go straight to storage.
- Never serve uploads from the same place as your app code.
- Generate your own file names. Never trust the uploaded name.

---

## 10. Personal data and logging

**Risk:** Phone numbers, emails, LINE IDs, or photos end up in logs, screenshots, or public repos.

**Fix**
- Collect the minimum.
- Don't `console.log` user objects or tokens.
- Use fake data (`081-000-0000`, `test@example.com`) in tests and screenshots.
- Error messages for users: "Something went wrong, try again." Details go to server logs only.
- Thailand's PDPA applies: tell users what you collect and why, and let the team lead know before launch.

---

## 11. Rate limiting and abuse

**Risk:** Bots hammer your login or contact form, or trigger thousands of emails and LINE pushes (which can cost money and use up quota).

**Fix**
- Backend rate limit per IP and per user on login, forms, and anything that sends a message.
- Add a CAPTCHA (e.g. Cloudflare Turnstile) to public forms.

---

## 12. Public repo accidents

**Risk:** A private project becomes public with secrets inside.

**Fix**
- Create repos as **private**.
- Before making any repo public, run the secret search (Section 1) on the whole history.
- Enable GitHub secret scanning and Dependabot alerts in repo settings.

---

## Quick pre-deploy command list

```bash
npm run lint
npm test
npm run build
npm audit --audit-level=high
git grep -n -i -E "sk_live|secret|password|api[_-]?key" -- . ':!package-lock.json' ':!*.md'
git status   # confirm no .env files are staged
```

If all pass, then tell Claude: **"Run the security gate and give me a pass/fail table."**

---

## If something goes wrong

1. **Don't panic and don't hide it.** Tell the team lead right away.
2. **Rotate** any key or secret that might be exposed.
3. **Take the site down** or disable the feature if data is at risk.
4. **Write down** what happened, when, and what was exposed.
5. **Fix, test, then redeploy.**
