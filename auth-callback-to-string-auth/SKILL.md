# Zero Auth Migration: Callback to String Auth

This skill migrates Zero applications from callback-based auth to string-based auth, as required by Zero 0.25+.

## When to Use

Use this skill when upgrading a Zero application from versions prior to 0.25 that uses callback-based authentication (where `auth` is a function) to string-based auth with the Connection Status API.

## What This Migration Does

### Before (0.24 and earlier)

```ts
// Auth was a callback that Zero called when it needed a token
const opts = {
  auth: async (error?: "invalid-token") => {
    if (error) {
      await refreshToken();
    }
    return getTokenFromCookie();
  },
};
```

### After (0.25+)

```ts
// Auth is now a string (the token itself)
const opts = {
  auth: getToken(), // returns string | undefined
};

// Use Connection Status API to detect auth failures and reconnect
function ConnectionMonitor() {
  const zero = useZero();
  const connectionState = useConnectionState();

  useEffect(() => {
    if (connectionState.name === "needs-auth") {
      refreshToken().then((token) => {
        if (token) {
          zero.connection.connect({ auth: token });
        }
      });
    }
  }, [connectionState.name, zero]);

  return null;
}
```

## Migration Steps

### 1. Convert Auth Callback to String + Connection Monitor

**Find the auth callback pattern:**

- Look for `auth: async (error?)` or `auth: () =>` in Zero initialization
- Usually in a file like `zero-init.tsx`, `zero-provider.tsx`, or similar

**Create token helper functions:**

```ts
// Export simple token getter and refresher
export function getToken(): string | undefined {
  // Return token from cookie, localStorage, etc.
  return getCookieValue("jwt");
}

export async function refreshToken(): Promise<string | undefined> {
  // Call your refresh endpoint
  await fetch("/api/auth/refresh", { credentials: "include" });
  return getToken();
}
```

### 2. Convert Auth Callback to String + Connection Monitor

**Update Zero initialization:**

```ts
// Change from callback to string
const opts = {
  // ...other options
  auth: getToken(),  // String, not function
};

return (
  <ZeroProvider {...opts}>
    <ConnectionMonitor />  {/* Add this */}
    {children}
  </ZeroProvider>
);
```

**Add ConnectionMonitor component:**

```tsx
import { useConnectionState, useZero } from "@rocicorp/zero/react";
import { useEffect } from "react";

function ConnectionMonitor() {
  const zero = useZero();
  const connectionState = useConnectionState();

  useEffect(() => {
    if (connectionState.name === "needs-auth") {
      refreshToken().then((token) => {
        if (token) {
          zero.connection.connect({ auth: token });
        }
      });
    }
  }, [connectionState.name, zero]);

  return null;
}
```

## Misc Other Changes in 0.25

These additional changes may be needed when upgrading to 0.25+:

### ExpressionBuilder Template Parameter Order

The generic parameter order for `ExpressionBuilder` has changed:

```ts
// Before (0.24)
ExpressionBuilder<Schema, TableName>

// After (0.25+)
ExpressionBuilder<TableName, Schema>
```

### Enable Legacy Mutators

If using the old mutator style, add `enableLegacyMutators` to schema:

```ts
const schema = createSchema({
  enableLegacyMutators: true,
  // ... tables
});
```

### Switch to tx.run() for Queries in Mutators

In custom mutators, `tx.query` is now accessed via `tx.run()`:

```ts
// Before (0.24)
const item = await tx.query.tableName.where(...).one();

// After (0.25+)
const item = await tx.run(tx.query.tableName.where(...).one());
```

## Verification

1. Check for type and build errors however it correct for the app
2. Test the app manually:
   - Login works
   - Token refresh works when token expires
   - App reconnects after auth errors

## Resources

- Zero Docs: https://zero.rocicorp.dev/docs/auth
- Connection Status: https://zero.rocicorp.dev/docs/connection
- Release Notes: https://zero.rocicorp.dev/docs/release-notes/0.25
- LLM Context: https://zero.rocicorp.dev/llms-full.txt
