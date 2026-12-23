# duckdb-extensions

A signed DuckDB 2.0 extension repository: the builds duckstack boots, where community has no DuckDB 2.0 build
or serves an older one.
Each file is signed with this publisher key (fingerprint `sha256:451b1e602206b93df6d1f6377fdebbb0d2d257b4bdc7dee2dbee8085427a4b8f`).

```sql
SET allow_extension_repositories = 'allowed';
CREATE EXTENSION REPOSITORY duckstack_local
WITH PREFIX 'https://raw.githubusercontent.com/asubbarao/duckdb-extensions/main'
USING PUBLIC KEY '<key in asubbarao/duckstack server/local_repository.sql>';
INSTALL hostfs FROM duckstack_local;
LOAD hostfs;
```

| extension | source | license |
|---|---|---|
| hostfs | [asubbarao/hostFS](https://github.com/asubbarao/hostFS/tree/duckdb-2.0) at `c60bbc1`: [gropaul/hostFS](https://github.com/gropaul/hostFS) `29017b2` ported to the DuckDB 2.0 API, with its bundled ghc::filesystem retrying `opendir`/`readdir`/`read` only on a failed EINTR (as upstream ghc now does) | MIT, see `LICENSE-hostfs` |
| quackapi | [asubbarao/quackapi](https://github.com/asubbarao/quackapi) `c0260c2` on `osx_arm64`, `osx_amd64`, `linux_amd64` and `linux_arm64`, each the artifact of that commit's extension-ci-tools run (45450809950), signed here. It includes `quackapi_selfdispatch`; community serves older `afc31ea` for 2.0 | the quackapi repository's license |
| sitting_duck | [teaguesterling/sitting_duck](https://github.com/teaguesterling/sitting_duck) `67e6381` plus commit `caaf3fc`, which adds a `tsx` language parsed with tree-sitter-typescript's tsx grammar (`.tsx` was parsed with the typescript grammar, so JSX came out as ERROR nodes). The commit is not yet published or proposed upstream | Apache-2.0, see `LICENSE-sitting_duck` and `NOTICE-sitting_duck` |

Platforms: `osx_arm64` (built on the Mac) and `linux_amd64` (built by each source repository's extension-ci-tools workflow, then
signed here), so duckstack's boot check runs on Linux. quackapi also has `osx_amd64` and `linux_arm64`. sitting_duck is built
for `osx_arm64` and `linux_amd64` from the same source revision and DuckDB v2.0.0.

## Built for DuckDB 2.0, waiting for a signature

These three are not in `v2.0.0/` yet, so `INSTALL` does not find them. The unsigned `linux_amd64` builds are in
`unsigned/v2.0.0/linux_amd64/`. DuckDB loads an unpacked one by its path when it was started with `-unsigned`. Signing them and
moving them to `v2.0.0/linux_amd64/` publishes them. There is no `osx_arm64` build yet: it has to be built on a Mac.

| extension | source | license |
|---|---|---|
| parser_tools | [asubbarao/duckdb_extension_parser_tools](https://github.com/asubbarao/duckdb_extension_parser_tools/tree/claude/project-thread-7ykxrx) at `155f553`: [hotdata-dev/duckdb_extension_parser_tools](https://github.com/hotdata-dev/duckdb_extension_parser_tools) ported to the DuckDB 2.0 API, with functions found in subqueries and in set operations | MIT, see `LICENSE-parser_tools` |
| gh | `source/gh` here: [carlopi/duckdb-gh](https://github.com/carlopi/duckdb-gh) at `10d642a` plus `source/gh/duckdb-2.0.patch` (already applied) | MIT, see `LICENSE-gh` |
| jev | [asubbarao/duckdb-jev](https://github.com/asubbarao/duckdb-jev/tree/claude/project-thread-7ykxrx) at `a9f2df3`: [judoaseeta/duckdb-jev](https://github.com/judoaseeta/duckdb-jev) ported to the DuckDB 2.0 API, with cached answers kept apart per model, endpoint and key | MIT, see `LICENSE-jev` |

To build `gh`, clone DuckDB v2.0.0 into `source/gh/duckdb` and
[extension-ci-tools](https://github.com/duckdb/extension-ci-tools) into `source/gh/extension-ci-tools`, then run `make` there.
