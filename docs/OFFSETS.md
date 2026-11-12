# Offset provenance

RobRun depends on managed-field offsets from one Unity IL2CPP snapshot. The
generated headers are committed so a normal build does not need the game, a dump,
or Python. Regenerate them after every game patch and review the diff.

## Committed artifacts

| File | Generator | Purpose |
|---|---|---|
| `src/overlay/robrun_offsets.h` | `tools/gen_offsets.py` | Primary managed field offsets |
| `src/overlay/robrun_sdk_offsets.h` | `tools/sdk_offsets.py` | Supplemental CppSDK fields |
| `offsets/robrun_offsets.json` | `tools/gen_offsets.py` | Field report and source hashes |
| `offsets/robrun_sdk_offsets.json` | `tools/sdk_offsets.py` | Supplemental field report |
| `offsets/robrun_rig.json` | offline rig exporter | Bone palette and weighted-mesh provenance |

### Primary snapshot

```text
Game:              ROB RUN
IL2CPP metadata:   39, x86_64
GameAssembly.dll:  179ffa488dd83598d67eacb991268c04230ceb839decac4bac1d923ec7cddc9c
global-metadata:   ecfc50f5406fda756f3304f04f5331ff0768394b036ba37c1c3af7597ae11ecf
Dump:              dump-update-20261107-131900
```

### Supplemental CppSDK snapshot

```text
CppSDK/Models.hpp   7ec618e8acf6f8ac6a9fbd0ad64facf81203e2ab4b4f8155a573be70c79ab098
CppSDK/Battle.hpp   3aa3b6372cbb764c00a8428976be6565f31257a7f591e9c4687e68c1a5b459a9
CppSDK/Game.hpp     277abd6addda8648be90545a3674d2a2ef603ea55839320583c854801dbf4226
CppSDK/Global.hpp   e92e02f1489680638684ee39220794d61c1d9d1013111e9badbc4548264654fa
```

The dump inputs are not included in this repository. Supply the exact dump and
matching binary; do not reuse sample addresses or assume that one matching field
proves runtime compatibility.

## Regenerate the primary header

`tools/gen_offsets.py` needs `types.csv`, `fields.csv`, `methods.csv`,
`manifest.json`, and the matching `GameAssembly.dll`.

```powershell
python .\tools\gen_offsets.py `
    --root 'C:\Path\To\Game' `
    --dump 'C:\Path\To\Dump' `
    --header .\src\overlay\robrun_offsets.h
```

The report is written to `offsets/robrun_offsets.json`. Always pass `--header`;
the script has no implicit output path. Review missing fields and static-global
candidates before rebuilding. Candidate vote counts do not identify active
instances by themselves.

## Regenerate the supplemental header

`tools/sdk_offsets.py` needs `Models.hpp`, `Battle.hpp`, `Game.hpp`, `Global.hpp`,
and the matching `DumpManifest.sha256` in the parent directory.

```powershell
python .\tools\sdk_offsets.py --sdk 'C:\Path\To\CppSDK'
python .\tools\sdk_offsets.py --sdk 'C:\Path\To\CppSDK' --check
```

`--check` compares the generated output without writing. The audit tool also
checks both headers against the binary:

```powershell
python .\tools\audit_unityentry_offsets.py `
    --sdk 'C:\Path\To\CppSDK' `
    --binary 'C:\Path\To\Game\GameAssembly.dll'
```

Review mismatches before rebuilding. Native Unity offsets, generic payloads,
method RVAs, and live object identities need separate verification.

## Rig data

`offsets/robrun_rig.json` preserves the palette, weighted/optional bone metadata,
and source export information used by the chamfer mesh. Do not reorder palette
indices to work around a runtime issue; regenerate the rig and mesh data instead.

## Compatibility rules

- Field offsets are snapshot-specific. A game update can invalidate them without
  changing the executable's imports or class names.
- Class and namespace names are validated at runtime, but validation does not
  guarantee that a field still has the same meaning.
- Keep `GameAssembly.dll` and `global-metadata.dat` hashes together. Mixing
  snapshots produces plausible-looking but incorrect reads.
