# .NET notes

Checked against the libraries' documentation in December 2026. Confirm the current API
before relying on a signature; this file names what to reach for, not how every overload works.

## Choosing a property-testing library

Use what the test project already references. If it references none, ask the user which to
add to the worktree; do not choose silently.

| Library | Fits when | Notes |
|---|---|---|
| CsCheck | C# projects, any test framework | Generators compose with `Gen`/`Select`; `Sample` runs a predicate and shrinks a failure; `SampleModelBased` checks an implementation against a simple model over generated operation sequences; also has concurrency testing. A failure reports a seed; pass `seed:` (or set `CsCheck_Seed`) to replay. |
| FsCheck | F# projects, or teams already using it from C# | Mature, with xUnit and NUnit integrations. Replays from the seed in its failure message. |
| Hegel (`Hegel`, `Hegel.Xunit`) | Teams that want the same engine across languages | Developed in part by Hypothesis developers. `Hegel.Xunit` adds `[HegelTest]` for xUnit v2. Check its license and current maturity before adopting; the site states neither. |

Whatever the library, a candidate must carry the seed and the exact command that replays it.

## Property shapes that work well in .NET code

- **Serialization round-trip:** `Deserialize(Serialize(x)) == x` for any generated `x`,
  including nulls, empty collections, extreme numbers and non-ASCII strings.
- **Idempotent handler:** a command or message handled twice leaves the same state as once.
  Generate retry and duplicate-delivery sequences.
- **Model-based aggregate:** generate operation sequences against a domain aggregate and a
  dictionary- or list-based model; compare after each step (CsCheck `SampleModelBased`).
- **Conservation:** money or stock totals are equal before and after any sequence of
  transfers, reservations and cancellations.
- **EF Core mapping:** an entity saved and reloaded through the in-memory or SQLite provider
  equals the original. Treat provider differences from the production database as a
  `needs_validation` risk, not a fault.

## In-process fault injection

Keep faults deterministic: let the property's generator decide **which** fault happens
**when**, so the seed replays it. Do not rely on random injection rates during a hunt.

| Fault | Seam | How |
|---|---|---|
| Time jumps forward, timers fire | `TimeProvider` injected | `FakeTimeProvider` (`Microsoft.Extensions.TimeProvider.Testing`): `Advance` or `SetUtcNow` move time forward and fire due timers |
| Clock goes backwards or skews | `TimeProvider` injected | `FakeTimeProvider.AdjustTime` changes the clock without firing timers; `SetUtcNow` rejects going backwards |
| Dependency throws, times out or returns an error | Polly v8 resilience pipeline | Polly's chaos strategies (formerly Simmy): `AddChaosFault`, `AddChaosLatency`, `AddChaosOutcome`, `AddChaosBehavior`, placed last in the pipeline. See below for keeping them deterministic |
| HTTP dependency misbehaves | `HttpClient` from DI | A test `HttpMessageHandler` that returns generated status codes, delays, duplicate or reordered responses |
| Message delivered twice or out of order | Message handler or bus abstraction | Feed the handler a generated delivery sequence directly |
| I/O fails mid-write | A file-system abstraction (`System.IO.Abstractions` or the code's own) | A fake that throws or truncates at a generated point |

**Deterministic Polly chaos.** Set `InjectionRate = 1.0` and decide per call with
`EnabledGenerator`, which every chaos strategy has: it reads the property's script for this
call (for example from the `ResilienceContext` or a test-owned queue of generated decisions)
and returns `false` for "no fault". The strategy's own generator then returns which fault,
outcome, delay or behavior the script chose. Do not rely on a generator returning "nothing"
to mean no fault: that is documented for `FaultGenerator` (`null`) and the latency generator
(`TimeSpan.Zero`), but not for the outcome or behavior strategies. Leave the random
`InjectionRate` mechanics for live chaos experiments, not hunts.

Code that calls `DateTime.UtcNow`, `new HttpClient()` or `File.*` directly has no seam.
Report it as a testability finding; do not refactor production code during a hunt.

## Running

- Run only unit-test projects: `dotnet test <project> --filter <property tests>`.
- Skip projects or tests that need containers, real databases or network services, and list
  them as not examined.
- Pin case counts in the test (or via the library's environment variable) so a replay runs
  the same budget.
