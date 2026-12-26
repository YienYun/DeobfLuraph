# Delivered outputs

Every script the Chilli hub ships, deobfuscated and **committed on purpose**: each
number in `TECHNICAL.md`, and every claim about "the same input gives the same
file", has to stay checkable against the exact bytes it was measured on.
Regenerating overwrites the reference, so a change in the output is a change in
the diff, not a claim in a chat.

## The hub family

`tienkhanh1/Chilli-Hub-Script` carries `RideAPet`, `StealAnEggg` and
`JumpForAnimals`; `tienkhanh1/spicy` (the hub's own library repo) carries the UI
engine, the join script and the key-system version. All of them are here or
accounted for below.

| file | lines | obfuscator | result | stability |
|---|---|---|---|---|
| `RideAPet.luau` | 11,038 | Luraph v15.1 | devirtualized, 716 functions | byte-identical across runs |
| `StealAnEggg.luau` | 37,558 | Luraph v15.1 carrier | `payload-source`: the loader carries the hub script as plain Luau (2,204 functions) | byte-identical |
| `JumpForAnimals.luau` | 7,103 | Luraph v15.1 | devirtualized, 457 functions, 0 unlifted blocks — the deepest lift in the set | byte-identical, with `--time-pin 1700000000` (the hub names its UI objects from `math.random`; unpinned, every run traces a different script) |
| `ChilliLibraryEngine.luau` | 3,667 | Luraph v15.1 carrier | `payload-source` (474 functions) — the UI engine the whole hub runs on | byte-identical |
| `PrivateServer.luau` | 904 | Luraph v14.4.2 | devirtualized, 20 functions | byte-identical |
| `StealABrainrot.luau` | 18,750 | Luraph v15.1 | devirtualized, **1,029 functions, 0 unlifted blocks** at 25 rounds; the offline run stops on `attempt to compare number < userdata`, so what it never executed is spelled out in the file's closing comment | **not** reproducible: the run walks a different path each time (repeat runs landed at 15,281 / 15,384 / 18,699 / 18,750 lines), so this file is one specific run — sha256 `c0a20f59…4e94`. Every one of those runs now parses: the walk's unknown values used to reach the output as `nil.X`, which is a parse error |
| `RideAPet.studio_loader.luau` | 25 | — | paste-ready loader for `--studio` (port 34880) | written by the engine |
| `StealAnEggg.luarmor.json` | — | — | the Luarmor report the run wrote next to the output | — |

## Two Blox Fruits samples (2026-11-04)

A different family, from a different place, tested on request: `Blossom/v9.3.luau`
(`bloxfruitsnokey/Blossom`) and `BloxFruits.lua` (`teddyhubdev/diepvy`). Neither is
a single script, and neither lifts like the Chilli set.

| file | lines | obfuscator | what it is |
|---|---|---|---|
| `BlossomLoader.luau` | 33 | Luraph v14.9 | **complete**: the sample is a loader. Lifted, it is the two `loadstring(game:HttpGet(...))()` calls and the UI tabs it builds |
| `BlossomCore2.luau` | 5,375 | Luraph v14.9 | **the usable one**: `core2` from the same repo, 43 functions, byte-identical on re-run. Same cheat, a build whose dispatch the v14 model follows |
| `BlossomCore.luau` | 46 | Luraph v14.9 | **partial**: the file the loader actually fetches (1.1 MB). The lift decodes the global setup (`FARM_RANGE`, `Root`, the service handles, the flags) and stops at `numeric for with symbolic bounds` at `0:2216` |
| `DiepvyBloxFruits.luau` | 17 | Luraph v15 | **partial**: 2.8 MB, 0.80 detection confidence. The run gets as far as `getrawmetatable(game)` and stops at `instruction keeps re-decoding itself` (`161:109`) |

The chain for Blossom is three files, not one:

    Blossom/v9.3.luau          Luraph v14.9  -> lifts completely (the loader)
      +-> core.luau            1.1 MB        -> Luraph v14.9 again (the cheat)
      +-> Blossom/ui.luau      121 KB        -> plain Luau, nothing to deobfuscate

`BlossomCore.luau` is honest about where it stops: the `-- devirt:` comments name
the construct and its pc. Both partial files still compile (`luac` 10/10) and
have no unresolved register reads, so they are readable evidence of what the VM
decoded — not a runnable cheat, and not presented as one.

Not delivered, with the reason:

| input | why |
|---|---|
| `JoinScript.lua` (Luraph v14.4.1) | its top level decodes to nothing offline: the lift writes one line, the guard reports a failed lift and the run leaves a behaviour trace instead. Nothing is handed over as a "result" for it. |
| `Grow-a-Garden` | Prometheus (detected 0.85). This build is Luraph-only and a new obfuscator family is not in scope, so it is identified and refused, not half-lifted. |
| `JoinScript` detail | the file that *does* work at v14.4.x (`PrivateServer`) recovers 20 functions; this one's top level decodes to nothing, so it stays a behaviour trace. |

## How they were produced

```bash
node deob.js dev/fixtures/input/RideAPet.lua     -o output/current/RideAPet.luau     --exec-rec
node deob.js dev/fixtures/input/StealAnEggg.lua  -o output/current/StealAnEggg.luau  --exec-rec
node deob.js dev/fixtures/input/JumpForAnimals.lua -o output/current/JumpForAnimals.luau --exec-rec --time-pin 1700000000
node deob.js dev/fixtures/input/http/chilli-library-engine.lua -o output/current/ChilliLibraryEngine.luau --exec-rec
node deob.js dev/fixtures/input/PrivateServer.lua -o output/current/PrivateServer.luau --exec-rec
node deob.js dev/fixtures/input/StealABrainrot.lua -o output/current/StealABrainrot.luau --exec-rec --devirt-rounds 25 --time-pin 1700000000   # the default 200 rounds is what runs out of memory
```

Inputs are not committed (`.gitignore`: `/dev/fixtures/input/`); their sha256s:

| fixture | bytes | sha256 |
|---|---|---|
| `RideAPet` | 338,756 | `14cd35cc227c94f314b789c2c0cc2afa40b780754262f3017d9aaf65c2660a79` |
| `StealAnEggg` | 529,242 | `41b5de74cc0fc687a884829357f2a7caf68d5b3519c9f30e1276e2698fdcd9ae` |
| `JumpForAnimals` | 503,353 | `f057a69b2c3b08e4e111225cd3ab98247fe0a50425a0f18eff13220be4af455d` |
| `ChilliLibraryEngine` | 183,544 | `ee8e0f4ff77739442fa8bafcbaa82321927501cd3e27f1b955c223f897d9c100` |
| `PrivateServer` | 83,547 | `01770f6d56d1b370bc53e69c027acce1c6208cd16488f8ecb4d2b24a17ba2ce2` |
| `Chilli Library` (plain, reference) | 415,445 | `9a029e0bc3c90b2dc3216438938bdc10100ef7b8d006d551c94135fb0c692fcb` |

## Checks that hold for all of them

```bash
node dev/scripts/luac.js output/current/*.luau      # every file compiles
node dev/scripts/freevars.js output/current/*.luau  # 0 unresolved register reads
node deob.js dev/fixtures/input/RideAPet.lua -o /tmp/again.luau --exec-rec
diff output/current/RideAPet.luau /tmp/again.luau   # identical
```

All but `StealABrainrot` are byte-identical on re-run, `JumpForAnimals` included. Two things
had to be fixed before that was true: the hub names its UI objects from
`math.random` (so the trace needs `--time-pin`), and the closing `devirt:` line
used to carry a count of what the run never executed — a number that moved
between runs that printed identical code. The count now lives in `--stats` and
the report; the file carries the sentence without it.

`RideAPet-cache.luau` (the `--http-cache` experiment that produced a *smaller*
result, kept for `TECHNICAL.md` §3) lives in `results/`, next to the earlier
Chilli artifacts.

These files are other people's code (Chilli Hub), kept as the measurement
targets of this engine.
