# Security Policy

## Reporting Security Vulnerabilities

If you discover a security vulnerability in this project, please report it by:

1. **Email:** Contact one of the team members listed in [About](adsai/src/app/about/page.tsx)
2. **GitLab:** Create a confidential issue in the repository

**Please do not:**
- Open public issues for security vulnerabilities
- Disclose the vulnerability publicly before it has been addressed

We will respond to security reports within 48 hours and work to patch verified vulnerabilities as quickly as possible.

## Security Best Practices

### Environment Variables & Secrets

**Critical Rules:**
- ⚠️ **NEVER** commit `.env` or `.env.local` files to version control
- ⚠️ **NEVER** hardcode API keys, tokens, or passwords in source code
- ⚠️ **NEVER** expose `SUPABASE_SERVICE_ROLE_KEY` in client-side code

**What to do:**
- ✅ Use `.env.local` for local development (already in `.gitignore`)
- ✅ Use GitLab CI/CD Variables for pipeline secrets
- ✅ Use Vercel Environment Variables for deployment secrets
- ✅ Copy `.env.example` to `.env.local` and fill in your own values
- ✅ Rotate keys immediately if accidentally exposed

### API Key Security

**TMDB API Key:**
- Low security risk (rate-limited, read-only access to public data)
- Still should not be committed to version control
- Can be exposed client-side if necessary

**Supabase Anon Key:**
- Safe for client-side use (protected by Row Level Security)
- Prefix: `NEXT_PUBLIC_` allows Next.js to bundle it for browser

**Supabase Service Role Key:**
- 🚨 **HIGHEST SECURITY RISK** - grants full admin database access
- MUST only be used server-side (API routes, Server Actions, server components)
- NEVER prefix with `NEXT_PUBLIC_`
- Rotate immediately if exposed

### What to Check Before Committing

Before every commit, verify:
- [ ] No `.env` or `.env.local` files staged
- [ ] No hardcoded URLs, tokens, or API keys in code
- [ ] Credentials only in placeholders (e.g., `YOUR_API_KEY_HERE`)
- [ ] Database credentials not in migration files or comments

### Accidental Exposure Response

If you accidentally commit credentials:

1. **Immediately rotate/revoke** the exposed keys:
   - Supabase: Generate new keys in Project Settings → API
   - TMDB: Regenerate API key in account settings
   - GitLab tokens: Revoke and create new ones

2. **Remove from git history** (if recent):
   ```bash
   git reset HEAD~1  # Remove last commit
   git push --force  # Force push (only if working alone)
   ```

3. **For older commits**, use `git filter-branch` or BFG Repo-Cleaner

4. **Update all environments** with new credentials:
   - Local: Update `.env.local`
   - GitLab: Update CI/CD variables
   - Vercel: Update environment variables

## Dependency Security

**Automated Updates:**
- Dependabot or Renovate should be enabled for automatic dependency updates
- Review and merge security patch updates promptly

**Manual Audits:**
```bash
cd adsai
npm audit
npm audit fix  # Apply automatic fixes
```

## Authentication Security

**Current Implementation:**
- Supabase Auth handles password hashing (bcrypt)
- Session tokens stored in HTTP-only cookies
- CSRF protection via Supabase SSR
- Row Level Security (RLS) policies enforce data access

**User Responsibilities:**
- Strong password requirements should be enforced
- Consider implementing 2FA in future iterations
- Rate limiting on auth endpoints (handled by Supabase)

## Production Security Checklist

Before deploying to production:
- [ ] All environment variables configured in Vercel
- [ ] RLS policies enabled on all Supabase tables
- [ ] HTTPS enforced (automatic with Vercel)
- [ ] CORS properly configured
- [ ] Input validation on all forms
- [ ] SQL injection prevented (using Supabase client, not raw SQL)
- [ ] XSS prevention (React auto-escapes by default)
- [ ] Content Security Policy headers configured

## Additional Resources

- [Supabase Security Best Practices](https://supabase.com/docs/guides/auth/auth-deep-dive/auth-deep-dive)
- [Next.js Security Headers](https://nextjs.org/docs/app/api-reference/next-config-js/headers)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---
