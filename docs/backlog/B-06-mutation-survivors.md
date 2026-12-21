---
id: B-06
title: "Pin what the first kaputt run left alive on the lines of two server fixes"
status: open
priority: P3
size: S
stage: stage-2-hygiene
---

# B-06 — What the first kaputt run left alive on the lines of two server fixes

`server`, `shared` and `client` now apply sborka's mutation convention: kaputt, with its version
pinned by sborka (youndie/kaputt#5). Nothing is instrumented until `mutationTest` is named.

`core` is not wired. It has no tests of its own; `server`'s tests cover it, and kaputt does not yet
run one module's mutants against another module's tests (youndie/kaputt#14).

The first run replayed two server fixes on the JVM target: `266a648`, which stops one crash from
becoming an outage, and #113 (`c424f52`), which re-keys the stored groups.

```bash
./gradlew --no-configuration-cache :server:mutationTest -Pmutation.since=266a648~1 -Pmutation.targets=jvm
```

That gave 251 mutants: 128 killed and 123 survived, 92 of them never executed, in 127 s.

| fix | killed | survived |
|---|---|---|
| `266a648` | 2 | 0 |
| #113 `c424f52` | 24 | 5 |

## The hole

**A tie on `first_seen` when two re-keyed groups merge** (`RefingerprintGroups.kt`, the
`if (holder.firstSeen < group.firstSeen || (holder.firstSeen == group.firstSeen && holder.id < group.id))`
condition). All five survivors are in the tie-break: `==` negated, `<` → `<=` twice, `<` negated, and
`&&` → `||`.

`RefingerprintGroupsTest` creates its two groups one after the other, so their `first_seen` differ.
The first clause decides, and the id tie-break never runs. Groups created in the same instant are
what a batch import or a clock with coarse resolution produces. The rule "the older survives, ties
to the lower id" is unpinned for them.

- AC: a test with two groups sharing `first_seen` keeps the lower id, and the five mutants die.
- Anchors: `server/src/commonMain/kotlin/io/github/youndie/katcher/db/RefingerprintGroups.kt`,
  `server/src/commonTest/kotlin/io/github/youndie/katcher/data/RefingerprintGroupsTest.kt`.

## Outside the fixes' lines

The same run left survivors in `Main.kt` (44), `Application.kt` (27), `RemaskCredentials.kt` (23) and
`KatcherMcpServer.kt` (16). These are lines other commits changed since `266a648~1`, mostly wiring
and the environment variable names in `ServerConfig.jvm.kt`. Neither is a hole: the tests build
their own application and never read the environment.

`RemaskCredentials.kt` is the exception worth a look before it is called covered.
