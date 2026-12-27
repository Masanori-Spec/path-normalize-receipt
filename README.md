# PathNormalizeReceipt

[配布ZIPをダウンロード](./PathNormalizeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline lexical Java NIO Path migration receipts on the Linux/POSIX-shaped default provider. 日本語: README.ja.md（配布ZIP内: README.ja.md）.

A relative-path operation can return a shorter spelling that is equal only after normalization, or an empty path (not the root). Resolving an absolute child can replace a base entirely. Normalizing a dot segment can collapse two paths previously unequal by Path.equals. A base with unmatched leading parent components can cause relativize to fail even though both operands are relative. This tool observes those changes on a small fixed set of synthetic lexical strings, then finds minimum permitted edits preserving nominated observations.

**No file is opened, resolved on disk, created, deleted, traversed or checked for existence using any fixture or operand path.** Path.of, lexical normalize/resolve/resolveSibling/relativize, component access and equality are the only pathname operations. No toAbsolutePath, toRealPath, URI conversion, Files APIs, link resolution, access/permission decision, security check, or file-identity conclusion. "/" is synthetic root syntax in this lexical model, not a request to examine a machine root.

Related tools have distinct scope: PathComponentReceipt evaluates GNU basename/dirname and suffix/output framing; DriveAnchorReceipt evaluates Windows path migration between Python and Node; BaseTether/BaseUrlReceipt evaluate XML Base or URL references; UriIdentityReceipt evaluates java.net.URI raw/decoded component identity. PathNormalizeReceipt instead checks Java NIO POSIX Path lexical composition, component boundaries, relative-path conversion and raw/normalized roundtrip identities. The real API supplies operations; the added value is independently checked finite comparative repair and standalone replay.

## Run

Python 3.10+ standard library, OpenJDK 21.0.13.1 with source-file launch/compiler support, Linux default provider (separator /). Verified CPython 3.12.16 and that runtime. Other OS/runtime or discrepancy HOLD. No extra packages, account, cost, or network; no real user paths are required or accepted.

    python3 path_normalize.py plan examples/01-empty-base-preserves-dot-spelling.json --out my-receipt.json --export my-replay
    python3 path_normalize.py check examples/01-empty-base-preserves-dot-spelling.json my-receipt.json
    python3 my-replay/replay.py my-replay/recipe.json --out-dir my-observation

Choose fresh output paths. First example: a/../b, b, ./b. Relativizing each against the old empty base preserves their lexical spellings; the candidate dot base returns b for all three on the measured implementation. They were all equal **after normalize** already, but not equal before normalize. One permitted edit restores the raw Path equality matrix and selected lexical paths. The export contains standalone Python/Java source, fixed recipe, trace, observations and final/evidence. The .final files are canonical ASCII JSON path strings plus LF, not pathname instructions or a safe file list. Do not interpret a successful receipt as a filesystem or authorization decision.

## Contract

UTF-8 JSON unique keys, ≤6 MB.

- version: integer 1.
- steps: 1–12 operation sites, each {"old":POLICY,"choices":[POLICY,...]} with 1–5 distinct permitted choices, first choice is candidate. Operations run sequentially on the retained lexical Path per occurrence, with same policy across all fixtures. Old need not be allowed.
- fixtures: 1–4 named sets, each {"paths":["a/../b","b","./b"]}, 1–8 bounded synthetic raw strings. Up to 48 characters and eight nonempty components. Only names listed below, empty, root slash and repeated/trailing slashes. Fixed intentionally invalid NUL examples also accepted.
- views: 1–60 selectors; for example {"id":"keep-spelling","fixture":"Main","stage":1,"metric":"selected","target":"old"}. Stage 0 is Path.of parsing before operations. Old/candidate hard observations; soft only contributes to tie-break. ≥1 hard selector. IDs: ASCII letter then at most 31 ASCII letters/digits/_/-.

Allowed names (letter case distinct): a,b,c,A,B,C,x,y,leaf,dir,item,item.txt,.hidden,..x,x..,a b,z-1, "." and ".." (exactly one or two dots; three-dot sequences are not supported). Slash is separator. The only intentionally invalid NUL raw strings are NUL, a-NUL-b, /a/NUL/b and a//NUL, encoded using JSON escapes; NUL is never treated as a shell delimiter. No arbitrary paths, non-ASCII, backslash, arbitrary program code, external path values, or actual filesystem queries.

Each POLICY has exact fields op, arg, start, end. Binary ops use arg as a fixed synthetic path and start=end=0. Unary or component ops use arg="", with fixed unused indices.

| op | meaning |
|---|---|
| identity | no change; start=end=0 |
| normalize | current.normalize(); start=end=0 |
| resolve | current.resolve(Path.of(arg)) |
| resolve_from | Path.of(arg).resolve(current) |
| resolve_sibling | current.resolveSibling(Path.of(arg)) |
| relative_from | Path.of(arg).relativize(current) |
| relative_to | current.relativize(Path.of(arg)) |
| name | current.getName(start), end=0 |
| subpath | current.subpath(start,end), half-open name interval, root excluded |

Indices start/end are bounded integers -1 through 16, intentionally allowing invalid bounds. Path operations may create a longer synthetic result through chaining; inputs and arguments remain bounded. No normalization is performed automatically except where Path.of or the actual named operation does so.

When an operation throws, the harness records its actual error and retains the previous valid Path for later diagnostic operations. It excludes the failed occurrence from that stage's selected set. This is the harness's explicit recovery policy, not a claim that Java automatically continues on exceptions. Initial Path.of failure has no retained Path and later entries receive synthetic initial_missing without a new API call. Final any missing or failed selected item is HOLD/no export.

## Receipt observations

- items: original raw string, prior lexical path (before), current Path snapshot if present (path string, root, parent, file_name, absolute, name_count, names from actual iterator, normalized string), operation, ok/error/error_index. InvalidPathException index -1 is a real measured possibility. IllegalArgumentException index null. initial_missing is a synthetic blocked marker. Failed operations may have current retained but ok=false.
- selected: path strings for successful items under this stage, null otherwise; empty string denotes an actual empty Path, not failure. ready means all selected operations succeeded and model/native matched.
- equal_matrix, compare_signs, starts_matrix, ends_matrix: actual Path.equals, sign of compareTo, startsWith(Path), endsWith(Path); no normalization unless already performed. normal_equal_matrix compares normalize().equals on each successful pair. All ordered pairs, null for either failed item. survivors enumerates actual LinkedHashSet first occurrence indices. equal_hash_ok checks equal pairs' actual hash consistency only, no numeric hash or hash-collision claim.
- roundtrip: for successful relative_from/relative_to, actual base, target, result, base.resolve(result), normalized back and target strings, exact_roundtrip for raw Path.eq, normalized_roundtrip for normalized Path.eq. No roundtrip assertion as a real file identity; no filesystem observation. A failed relativate has no roundtrip. 
- selected_count, error_count, invalid_path_count, relative_error_count, relative_count, exact_roundtrips, normalized_roundtrips, normalization_diffs (current lexical string vs normalize, including retained current paths), pair_count, equal_pair_count, normal_equal_pair_count, size/output_hex, state (entire stage), diagnostic. Byte output only when ready. Counts are finite occurrences, not unique filesystem resources.

The receipt records old/candidate/selected programs, traces, nominated view values and exact edit list. Search minimizes first changed site count from choice index 0, then count of changed listed observations from candidate (including soft), then lexicographic choice indexes. It exhausts every vector at the first feasible depth before certifying. Default cap 10,000 evaluations; lower with --cap. No proof for any unlisted input, file, platform or configuration.

Exit 0 match/repair or verified check; 3 HOLD, 2 invalid contract or I/O. hold_reference_invalid when old final invalid, hold_infeasible when no vector, hold_cap if proof depth incomplete, hold_native for wrong runtime/launch/timeout or typed native disagreement. No selected program or export for HOLD. Check recomputes entire receipt and search. New output paths only; unexpected I/O failure can leave incomplete output, not a filesystem transaction.

## Measured Linux JDK behavior

- Path.of collapses repeated slash, strips surplus trailing slash, preserves dot and dot-dot as lexical name elements. Empty Path has one empty name, an empty file name and null root/parent; root "/" has zero names and null file name/parent. They are different Path objects by lexical equality. getName/subpath produce relative names, not a rooted slice; root's indices are invalid.
- normalize cancels dot and ordinary name/parent pairs, drops leading unmatched parent names for absolute paths and retains leading parent names for relative paths. Other dot-containing names (.hidden, ..x, x..) remain ordinary.
- Absolute child overrides base; relative child appends lexically. An empty child keeps the base. resolveSibling uses the parent when it exists, otherwise returns the child. No current-working-directory anchoring or real-link semantics.
- relativize in the measured provider first accepts equal operands as empty; mixed absolute/relative kinds reject. The original empty-base case returns the other path directly, while other dot/dot-dot cases may normalize operands internally. Unmatched leading parent names in the remaining base can cause IllegalArgumentException even for same root type. The resulting relative path may be correct only in the explicitly observed normalized lexical sense.
- startsWith/endsWith test Path name boundaries, absolute/root constraints and concrete empty Path behavior, not string prefix/suffix. "item.txt" does not startWith the Path "item". Lower/uppercase names differ.
- Normalized path equality, raw path equality, and same actual file are different questions. In particular dot-dot around symbolic links may change real lookup behavior. This tool has **no** information about links, files, mounts, access, trust or identity. Never use its results as a path safety/containment or permission policy.

Only the Linux default provider and specified JDK, fixed ASCII synthetic lexical names, bounded chain and component indices. Windows/UNC, platform-specific providers, real data, arbitrary Unicode, actual absolute-path anchoring, Files/URI/network, mount/symlink/existence/safety analysis and performance/user-demand claims are outside scope.

## Verify

See VALIDATION.md and verification JSON. Product uses string split and stack normalization with own prefix logic; independent oracle uses tuple representations and iterative adjacent cancellation, separate prefix/suffix and relative algorithms, full-vector minimum policy enumeration. Real Java uses Path API directly.

    sha256sum -c SHA256SUMS
    python3 -B tests/oracle.py
    python3 -B tests/matrix.py --shard 0
    python3 -B tests/matrix.py --shard 1
    python3 -B tests/matrix.py --shard 2
    python3 -B tests/matrix.py --shard 3
    python3 -B tests/matrix_merge.py
    python3 -B tests/release.py

Official references: [Path Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html), [InvalidPathException](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/InvalidPathException.html), [FileSystem.getPath contract](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/FileSystem.html), [OpenJDK 21 update UnixPath implementation](https://github.com/openjdk/jdk21u/blob/master/src/java.base/unix/classes/sun/nio/fs/UnixPath.java) (moving source branch for corroboration; precise observed build reported separately, source is not bundled). MIT, retained inherited notices.
