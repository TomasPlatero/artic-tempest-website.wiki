This section collects common problems you might encounter while developing or running GuildBoard, along with suggested solutions.

\== Frontend Issues

\=== 1. Angular serve fails with missing environment file
*Problem:* `Error: Cannot find module 'src/environments/environment.ts'`

*Solution:* Ensure you have created the environment files:

```
src/environments/environment.ts
src/environments/environment.prod.ts
```

Copy from the sample templates if provided or create with the following minimal content:

```
export const environment = {
  production: false,
  BLIZZARD_CLIENT_ID: '',
  BLIZZARD_CLIENT_SECRET: '',
  RAIDIO_API_KEY: ''
};
```

\=== 2. ESLint configuration not found
*Problem:* `Error: No ESLint configuration found.`

*Solution:* Add `.eslintrc.js` to the project root with Angular ESLint settings, for example:

```js
module.exports = {
  root: true,
  overrides: [
    {
      files: ['*.ts'],
      parserOptions: { project: ['tsconfig.json'] },
      extends: ['plugin:@angular-eslint/recommended']
    }
  ]
};
```

\== Backend Issues

\=== 3. OAuth callback CORS error
*Problem:* `Access to fetch at ... from origin 'http://localhost:4200' has been blocked by CORS policy`

*Solution:* In NestJS, enable CORS in `main.ts`:

```ts
app.enableCors({
  origin: 'http://localhost:4200',
  credentials: true
});
```

\=== 4. Missing Supabase credentials
*Problem:* Backend throws `Missing environment variable SUPABASE_URL` or `SUPABASE_KEY`

*Solution:* Set the following in your backend `.env`:

```
SUPABASE_URL=https://xyz.supabase.co
SUPABASE_KEY=your-service-role-key
```

\== Common Errors

\=== 5. 401 Unauthorized when calling API
*Problem:* Requests to `/api/*` return HTTP 401.

*Solution:* Verify that the `Authorization` header includes a valid Bearer token:

```
Authorization: Bearer <accessToken>
```

Ensure your frontend uses the token returned by `/auth/callback` and attaches it in HTTP interceptors.

\=== 6. Rate limit exceeded
*Problem:* Received HTTP 429 Too Many Requests from Blizzard API.

*Solution:* Implement simple backoff and caching:

* Store recent responses in Supabase or in-memory cache.
* Throttle requests: limit to 1 call per second per endpoint.
* Use `Retry-After` header for automated retry.

*End of Known Issues & Troubleshooting.*
