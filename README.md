# awesome-kotlin

Kotlin libraries for structured concurrency and robust API clients.

**Developer preview · MIT**

## Choose a starting point

- [Coroutines](https://github.com/Kotlin/kotlinx.coroutines) — Use structured jobs for cancellable work with explicit ownership.
- [Serialization](https://github.com/Kotlin/kotlinx.serialization) — Keep wire DTOs distinct from screen models.
- [Ktor](https://ktor.io/docs/client-create-new-application.html) — Inject an HTTP engine to isolate transport setup.
- [Turbine](https://github.com/cashapp/turbine) — Assert emitted flow items, completion and failures in order.
- [Kotest](https://kotest.io/) — Generate inputs for property checks on parsers and reducers.

## Try it

Build a search stream with a 250 ms debounce. Emit terms at 0, 100 and 400 ms and inspect which calls start. Cancel the parent and assert that no child updates the UI afterward.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'Coroutines'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
