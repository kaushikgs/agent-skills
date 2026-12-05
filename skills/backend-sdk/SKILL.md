---
name: backend-sdk
description: Use the app-generator backend SDK when writing background jobs or other long-running work in a generated mini app's Node.js backend.
---

# Backend SDK

The backend starter includes `@kaushikgs/backend-sdk` as a workspace-relative package. Keep the package and its lockfile entry when adding backend dependencies. Import its public API in backend code. The runtime selects the cloud provider.

Register each active job before starting work that may outlive its HTTP request. Await registration before acknowledging a job if the caller relies on the hold. Release that job's handle when work succeeds, fails, or is cancelled.

```ts
import { registerLongRunningTask } from "@kaushikgs/backend-sdk";

const task = await registerLongRunningTask();
try {
  await processJob(job);
} finally {
  await task.complete();
}
```

Overlapping jobs each get their own handle. Completion is idempotent and a failed completion can be retried. On Sprites the SDK renews an expiring hold while the process runs. In local development the same API is a no-op. Register for the duration of active work only. Persist job progress separately if the work must recover after a crash.
