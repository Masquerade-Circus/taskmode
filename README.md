# TaskMode

**TaskMode lets you decide what happens when async calls overlap.** A `Task` wraps an operation and follows your chosen strategy: keep the latest result, run every call in order, skip new calls while busy, or restart the work. Each task lets you observe its state and request cancellation.

## Quick start: keep the latest search result

```sh
npm install taskmode
```

```js
import { Task } from "taskmode";

const names = ["Ada", "Adele", "Grace"];
let finishFirstSearch;
const slowResponse = new Promise((resolve) => {
  finishFirstSearch = resolve;
});

const search = new Task(async (query) => {
  if (query === "a") await slowResponse;
  return names.filter((name) => name.toLowerCase().startsWith(query));
});

const first = search.run("a");
const latest = search.run("ada");

console.log(await latest); // ["Ada"]
finishFirstSearch();
await first;
console.log(search.data()); // ["Ada"], even after the older search finishes
```

The older search in this example ignores the abort signal. The default strategy, `takeLatest`, still keeps its result out of the task's state.

## Choose your entry point

### Node.js: ESM or CommonJS

The package manifest declares Node.js `>=22.0.0`. The support policy covers only branches in Active LTS or Maintenance LTS, starting with the oldest branch still in LTS that meets the declared minimum. Check the [official Node.js release schedule](https://nodejs.org/en/about/previous-releases#release-schedule) when choosing a version.

TaskMode uses the runtime's `AbortController`. Import `taskmode` for compiled ESM (`dist/index.mjs`) or use `require("taskmode")` for CommonJS (`dist/index.js`). Both entries have TypeScript declarations.

```js
const { Task } = require("taskmode");
```

### Browser script

The UMD bundle is `dist/index.min.js`. It supports CommonJS and AMD. In a browser with `AbortController` and neither module loader, a classic script exposes the `Taskmode` global. The versioned package path for a CDN such as UNPKG is `taskmode@1.0.0/dist/index.min.js`. This example serves the bundle from a `dist` directory next to the page:

```html
<script src="./dist/index.min.js"></script>
<script>
  const normalize = new Taskmode.Task((text) => text.trim());
  normalize.run("  Ada  ").then((name) => console.log(name)); // Ada
</script>
```

### TypeScript source

`import { Task } from "taskmode/source"` loads the unbundled TypeScript (`src/index.ts`) in Bun or a tool that transpiles TypeScript dependencies. For ordinary Node.js use `taskmode` to load compiled JavaScript.

## API

### Create and run a task

`new Task<TArgs, TResult>(handler: TaskHandler<TArgs, TResult>, options?: TaskOptions<TArgs, TResult>)` creates a task for one operation. The handler receives `(args, { signal })` and returns either `TResult` or `Promise<TResult>`. `options` accepts a `strategy` and two optional callbacks: `onSuccess(result, args)` and `onError(error, args)`.

`run(args: TArgs)` returns `Promise<TResult | null>`. A successful run resolves with its result. An operation that fails without being cancelled rejects with its error. Skipped or aborted runs resolve with the result currently stored on the task, or `null` if there is none.

| Strategy | What happens when you call `run()` again |
| --- | --- |
| `takeLatest` (default) | Starts the new run, signals the previous one to abort, and ignores the older completion. Use it when only the latest result belongs in the UI. |
| `enqueue` | Runs calls one at a time in submission order. A failed run rejects its own promise and the queue continues. |
| `drop` | While a run is active, skips the new call and immediately returns a promise for the stored result. It does not wait for the active run. |
| `restartable` | Signals the current run to abort and starts its replacement without waiting for the old handler to stop. |

### Read and observe state

| Member | What it returns or does |
| --- | --- |
| `get state(): Readonly<TaskState<TResult>>` | Returns a shallow-frozen snapshot with `status`, `running`, `result`, and `error`. The status is `idle`, `running`, `success`, `error`, or `cancelled`. Freezing the snapshot does not freeze the result itself. |
| `data(): TResult \| null` | Returns the last stored successful result, or `null` if no result is stored. |
| `error(): unknown` | Returns the stored error, or `null` if no error is stored. |
| `on(event, callback): () => void` | Subscribes a callback and returns a function that removes it. |
| `off(event, callback): void` | Removes the given callback for that event. |

| Event | Callback payload |
| --- | --- |
| `state` | The updated state snapshot. |
| `success` | The successful result. |
| `error` | The error from the run. |
| `cancel` | The arguments of the cancelled run. This event comes when the cancelled handler settles if it is still the current run and has not been reset. |

### Cancel or reset

- `cancel(): void` signals the current run to abort and sets the state to `cancelled`. With no current run, it does nothing.
- `reset(): void` signals the current run to abort, restores `idle`, and clears the stored result and error.

Cancellation is cooperative. Pass `signal` to operations that accept it, such as `fetch`, or check it in your handler. Changing the task's state does not force the handler to stop or undo side effects. With `enqueue`, neither `cancel()` nor `reset()` clears waiting calls. TaskMode keeps its state and queue in memory and does not schedule jobs or persist them across restarts.

## Develop

1. Fork `Masquerade-Circus/taskmode` on GitHub and clone your fork.
2. Add or edit the code, tests, or documentation for your change.
3. With npm and Bun installed, run these commands from the repository root:

   ```sh
   npm ci
   bun run build
   bun run test
   ```

4. Open a pull request against TaskMode and describe what changed and how you checked it.

## License and origin

TaskMode is licensed under Apache-2.0. See [LICENSE](LICENSE).

This code was extracted from the Tasks module (`valyrian.js/tasks`) from [Valyrian.js](https://github.com/Masquerade-Circus/valyrian.js) so other frameworks and tools can reuse its execution strategies and task state without the framework.
