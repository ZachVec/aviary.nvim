# Hawk glossary

| Term | Meaning | Avoid |
| --- | --- | --- |
| Review | A tab for comparing Git versions in a fixed worktree. | |
| Snapshot | The comparison for one Review tab, including its input rows, latest change rows and title. | |
| Style | The rule that chooses the baseline for a comparison. | mode |
| Endpoint | One side of a comparison, given by a Git revision or `::index` for the worktree's staging area. | |
| Metadata row | An input row that holds a draft value for the comparison. | |
| Diff row | A file change with captured Git metadata and blob IDs for preview. | |
| Read mark | The `[ ]`/`[x]` state of a diff row. A refresh keeps it for an unchanged change. | |
| Change identity | The paths, status, kind and captured blob IDs that decide whether a read mark survives a refresh. | |

Interface and lifetime contracts live in [Hawk and Tab](../../lua/aviary/hawk/init.lua)
and [Snapshot](../../lua/aviary/hawk/snapshot/init.lua). See the
[architecture](./architecture.md) for relationships and the
[manual](../hawk.md#review) for behavior.
