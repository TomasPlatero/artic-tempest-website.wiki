This section outlines the security policies, tools, and best practices for GuildBoard.

\== Security Policy

GuildBoard adheres to the following policy for reporting and handling vulnerabilities:

* Open a [[private security advisory](https://chatgpt.com/security/advisories/new)](../../security/advisories/new) on GitHub.
* Alternatively, email the security team at **[[security@guildboard.dev](mailto:security@guildboard.dev)](mailto:security@guildboard.dev)**.
* Response time: within 72 hours.
* Resolution target: critical issues fixed within 7 days.

\== Dependency Management

GuildBoard uses automated tooling to keep dependencies secure:

* **Dependabot**
  \*\* Configuration via `.github/dependabot.yml`
  \*\* Updates checked weekly for `npm` ecosystem in `/` directory.
  \*\* Automatically opens PRs for minor and version updates.

* **Secret Scanning**
  \*\* Detects committed secrets in code.
  \*\* Alerts and suggestions to remove leaked tokens.

\== Code Scanning

GuildBoard integrates both static analysis and linting:

* **ESLint**
  \*\* Enforces Angular and TypeScript coding rules.
  \*\* Reports style and potential runtime issues.

* **CodeQL Analysis**
  \*\* Configured in `.github/workflows/codeql-analysis.yml`
  \*\* Scans TypeScript and JavaScript for common vulnerabilities.
  \*\* Runs on push, pull request, and weekly schedule.

\== CORS and OAuth Security

* **CORS** configured in NestJS (`main.ts`):

---

app.enableCors({
origin: '[http://localhost:4200/](http://localhost:4200)',
credentials: true
});
---

* **OAuth2**
  \*\* Token exchange only on backend.
  \*\* Tokens stored securely in HttpOnly cookies or Supabase sessions.

\== Incident Response

1. Acknowledge receipt of vulnerability report.
2. Assign severity (low, medium, high, critical).
3. Communicate timelines and mitigations to stakeholders.
4. Publish patch and update security advisory.
5. Merge fixes into `develop` and release on `master`.

*End of Security section.*