# Release notes

<!-- do not remove -->

## 2.1.18

### New Features

- Retire `GhSyncTransport` and sequential `paged()`, adopt `op.pages()` via `Link` headers ([#256](https://github.com/AnswerDotAI/ghapi/pull/256)), thanks to [@jph00](https://github.com/jph00)


## 2.1.17

### Bug Fixes

- Find PR files across pages and preserve GitHub's patch text ([#255](https://github.com/AnswerDotAI/ghapi/pull/255)), thanks to [@jph00](https://github.com/jph00)


## 2.1.16

### New Features

- Look up branch tips and pull requests across repositories in one batch ([#254](https://github.com/AnswerDotAI/ghapi/pull/254)), thanks to [@jph00](https://github.com/jph00)


## 2.1.15

### Bug Fixes

- Run the prebuild script generated for each GitHub workflow ([#253](https://github.com/AnswerDotAI/ghapi/pull/253)), thanks to [@jph00](https://github.com/jph00)


## 2.1.14

### Bug Fixes

- Preserve row formatting in IPython and repository defaults in issue templates ([#252](https://github.com/AnswerDotAI/ghapi/pull/252)), thanks to [@jph00](https://github.com/jph00)


## 2.1.13

### Bug Fixes

- Keep notifications visible when their subjects are inaccessible ([#251](https://github.com/AnswerDotAI/ghapi/pull/251)), thanks to [@jph00](https://github.com/jph00)


## 2.1.12

### Bug Fixes

- Restore GitHub response decoding and guard file updates against concurrent edits ([#250](https://github.com/AnswerDotAI/ghapi/pull/250)), thanks to [@jph00](https://github.com/jph00)


## 2.1.11

### Breaking Changes

- Simplify creating, updating and deleting repository files ([#249](https://github.com/AnswerDotAI/ghapi/pull/249)), thanks to [@jph00](https://github.com/jph00)


## 2.1.10

### Bug Fixes

- Fix dependency parsing and event selection ([#248](https://github.com/AnswerDotAI/ghapi/pull/248)), thanks to [@jph00](https://github.com/jph00)


## 2.1.9

### New Features

- Add GhApi.default_branch() to retrieve a repository's default branch ([#247](https://github.com/AnswerDotAI/ghapi/pull/247)), thanks to [@jph00](https://github.com/jph00)


## 2.1.8


## 2.1.7

### New Features

- Preserve maxlen in PullRows.`_new` and delegate PullRows.`__init__` to L ([#246](https://github.com/AnswerDotAI/ghapi/issues/246))


## 2.1.6

### New Features

- Share `_LiveDefaults` instance across ops ([#245](https://github.com/AnswerDotAI/ghapi/issues/245))
- Require Python 3.11, migrate docs to [tool.docs], and clean up skill exports ([#244](https://github.com/AnswerDotAI/ghapi/pull/244)), thanks to [@jph00](https://github.com/jph00)


## 2.1.5

### New Features

- Trim combined-log step lines at the last ## line so trailing cleanup output is excluded from failed step logs ([#242](https://github.com/AnswerDotAI/ghapi/issues/242))
- Fold long ## blocks without errors or warnings in `failed_step_log` output, with a new fold parameter to disable it ([#241](https://github.com/AnswerDotAI/ghapi/issues/241))
- Fall back to the jobs ([#240](https://github.com/AnswerDotAI/ghapi/issues/240))

### Bugs Squashed

- Fix `load_gist` to pass only the gist id to gists.get ([#243](https://github.com/AnswerDotAI/ghapi/issues/243))


## 2.1.4

### New Features

- Add `generate_release_notes` parameter to `create_release` to let GitHub auto-generate notes from merged pull requests ([#239](https://github.com/AnswerDotAI/ghapi/issues/239))
- Rewrite skill docs for object-based discovery, add per-param GhApi docs, UTC-aware date2gh, branch-aware file sha lookups ([#238](https://github.com/AnswerDotAI/ghapi/issues/238))


## 2.1.3

### New Features

- Import APIError from fasttransport ([#237](https://github.com/AnswerDotAI/ghapi/pull/237)), thanks to [@jph00](https://github.com/jph00)
- Extract failed step logs from workflow run log zip archive, stripping ANSI codes, instead of parsing job logs by timestamp ([#235](https://github.com/AnswerDotAI/ghapi/issues/235))

### Bugs Squashed

- Update CLI flags for fastcore.script hyphenation ([#236](https://github.com/AnswerDotAI/ghapi/pull/236)), thanks to [@jph00](https://github.com/jph00)


## 2.1.2

### New Features

- Migrate transport import to fasttransport.core ([#234](https://github.com/AnswerDotAI/ghapi/issues/234))
- Add MAXLEN constant (180) for display line truncation and use it as default maxlen ([#233](https://github.com/AnswerDotAI/ghapi/issues/233))
- Truncate PR and failed-step-log output to 8k chars, show no PRs for empty PR lists ([#232](https://github.com/AnswerDotAI/ghapi/issues/232))


## 2.1.1

### New Features

- Add `list_prs` and `mark_done`, and return row objects from `gh_notifs` ([#231](https://github.com/AnswerDotAI/ghapi/pull/231)), thanks to [@jph00](https://github.com/jph00)

### Bugs Squashed

- add gql dep ([#222](https://github.com/AnswerDotAI/ghapi/pull/222)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 2.1.0

### New Features

- Rename per-call header kwarg from `_headers`= to `headers_`= for fastspec>=0.2.0 ([#230](https://github.com/AnswerDotAI/ghapi/issues/230))


## 2.0.7

### New Features

- Add GhGql.repo() owner/name helper, chunked parallel batch (`batch_chunk`=25), and paged() cursor pagination docs ([#229](https://github.com/AnswerDotAI/ghapi/issues/229))
- Replace gql-based GraphQL client with fastspec GqlClient using shipped distilled schema, adding chained queries and batching ([#228](https://github.com/AnswerDotAI/ghapi/issues/228))

### Bugs Squashed

- Fix `create_release` to default branch to the repo default instead of hardcoded master ([#227](https://github.com/AnswerDotAI/ghapi/issues/227))


## 2.0.6

### New Features

- Add CI triage helpers: concise check-status rows, `failed_step_log`, and dependency-order tools ([#226](https://github.com/AnswerDotAI/ghapi/issues/226))


## 2.0.5

### New Features

- Use public `mk_groups` from fastcore instead of private `_build_groups` ([#225](https://github.com/AnswerDotAI/ghapi/issues/225))


## 2.0.4

### New Features

- Add per-call owner/repo overrides to GhApi convenience methods via `gh_patch` ([#224](https://github.com/AnswerDotAI/ghapi/issues/224))
- Use xdir() for endpoint discovery in skill ([#223](https://github.com/AnswerDotAI/ghapi/issues/223))


## 2.0.3

### New Features

- Add `commit_tree` method to atomically create or update a branch with multiple file entries in a single commit ([#221](https://github.com/AnswerDotAI/ghapi/issues/221))


## 2.0.2

### New Features

- Add `make_latest` support to `create_release`, fix branch passing in `get_repo_contents` ([#220](https://github.com/AnswerDotAI/ghapi/issues/220))


## 2.0.1

### New Features

- Support repository issue templates in GhApi ([#219](https://github.com/AnswerDotAI/ghapi/issues/219))
- Make `load_gist` and `gist_file` sync-compatible by removing hard async, using `then` for lazy chaining ([#217](https://github.com/AnswerDotAI/ghapi/issues/217))
- Skill improvements and allow policies ([#215](https://github.com/AnswerDotAI/ghapi/pull/215)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 2.0.0

### Breaking Changes

- By default, GhApi is now async. All helper methods are async
  - `GhApi(sync=True)` gives you the v1-style sync interface, although helpers don't work with sync


## 1.1.0

### New Features

- Move notebooks to nbs/ subdirectory ([#213](https://github.com/AnswerDotAI/ghapi/issues/213))


## 1.0.16

### New Features

- Add rich markdown reprs to `read_issue` and `check_status` results ([#211](https://github.com/AnswerDotAI/ghapi/issues/211))


## 1.0.15

### New Features

- Add ghapi.skill ([#210](https://github.com/AnswerDotAI/ghapi/issues/210))
- Add gist helpers, `read_issue`/`read_pr`, and `check_status` methods; use threadpool for `get_repo_contents` ([#209](https://github.com/AnswerDotAI/ghapi/issues/209))


## 1.0.14

### Bugs Squashed

- Fixes missing dep: Add 'gql' dependency to pyproject.toml ([#207](https://github.com/AnswerDotAI/ghapi/pull/207)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 1.0.13

### Bugs Squashed

- Only decode non binary types ([#206](https://github.com/AnswerDotAI/ghapi/issues/206))


## 1.0.12

### New Features

- Use Content-Type to determine response parsing ([#205](https://github.com/AnswerDotAI/ghapi/pull/205)), thanks to [@erikgaas](https://github.com/erikgaas)


## 1.0.10

### New Features

- `GhApi.get_repo_contents` method ([#190](https://github.com/AnswerDotAI/ghapi/pull/190)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 1.0.9

### New Features

- Update API ([#203](https://github.com/AnswerDotAI/ghapi/issues/203))
- Add GraphQL support ([#202](https://github.com/AnswerDotAI/ghapi/pull/202)), thanks to [@erikgaas](https://github.com/erikgaas)
- Support for Python 3.13 and 3.14 ([#200](https://github.com/AnswerDotAI/ghapi/pull/200)), thanks to [@hugovk](https://github.com/hugovk)
- Add py.typed file so that typecheckers recognize this library as typed ([#194](https://github.com/AnswerDotAI/ghapi/pull/194)), thanks to [@jedesroches](https://github.com/jedesroches)


## 1.0.8

### Bugs Squashed

- rm `GitPython` dep ([#199](https://github.com/AnswerDotAI/ghapi/pull/199)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)



## 1.0.7

### New Features

- Avoid quoting slash, thanks @soemiran ([#196](https://github.com/AnswerDotAI/ghapi/issues/196))
- Create gist with imgs ([#195](https://github.com/AnswerDotAI/ghapi/pull/195)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 1.0.6

### New Features

- Automatically decode response based on path ([#183](https://github.com/fastai/ghapi/pull/183)), thanks to [@radam9](https://github.com/radam9)
- Expose timeout [#174](https://github.com/fastai/ghapi/pull/174)), thanks to [@HarikrishnanBalagopal](https://github.com/HarikrishnanBalagopal)

### Bugs Squashed

- Github now requires branch, author, and committer in file update calls ([#184](https://github.com/fastai/ghapi/issues/184))
- Remove the check which removes `None` values ([#171](https://github.com/fastai/ghapi/pull/171)), thanks to [@shreve](https://github.com/shreve)


## 1.0.3

### New Features

- add `authenticate` arg which allows unauthenticated `GhApi` clients even if `GITHUB_TOKEN` is set ([#150](https://github.com/fastai/ghapi/pull/150)), thanks to [@seeM](https://github.com/seeM)


## 1.0.1

### New Features

- warn if no GitHub token found ([#145](https://github.com/fastai/ghapi/issues/145))
- set `GITHUB_DEBUG=1` to print requests sent to GitHub


## 1.0.0

### New Features

- add `delete_file` and `create_file` ([#143](https://github.com/fastai/ghapi/issues/143))
- Add a "Documentation" link to the sidebar on PyPI ([#106](https://github.com/fastai/ghapi/pull/106)), thanks to [@nedbat](https://github.com/nedbat)
- Add support for media types ([#102](https://github.com/fastai/ghapi/pull/102)), thanks to [@lfdebrux](https://github.com/lfdebrux)

### Bugs Squashed

- Fix links to GitHub docs ([#136](https://github.com/fastai/ghapi/pull/136)), thanks to [@hwine](https://github.com/hwine)


## 0.1.21

### Bugs Squashed

- fix `create_gist`


## 0.1.20

### New Features

- add `create_gist` ([#129](https://github.com/fastai/ghapi/issues/129))

### Bugs Squashed

- `HTTP Error 422: Unprocessable Entity` returned for `issues.add_labels` in version `0.1.17` ([#69](https://github.com/fastai/ghapi/issues/69))


## 0.1.19

### New Features

- Remove need to URL-quote some parameters ([#54](https://github.com/fastai/ghapi/issues/54))


## 0.1.18

### Bugs Squashed

- `HTTP Error 422: Unprocessable Entity` returned for `issues.add_labels` ([#69](https://github.com/fastai/ghapi/issues/69))


## 0.1.17


### Bugs Squashed

- Fix ability to define scopes ([#53](https://github.com/fastai/ghapi/pull/53)), thanks to [@danpalmer](https://github.com/danpalmer)


## 0.1.15

### New Features

- make `actions_group` a context manager ([#33](https://github.com/fastai/ghapi/issues/33))


## 0.1.14

### New Features

- `text` property for `GhEvent` ([#23](https://github.com/fastai/ghapi/issues/23))

### Bugs Squashed

- broken links in index.html page ([#27](https://github.com/fastai/ghapi/issues/27))
- Bug: `paged` does not pass `kwargs` to operation ([#24](https://github.com/fastai/ghapi/issues/24))


## 0.1.13


### Bugs Squashed

- missing import in auth ([#21](https://github.com/fastai/ghapi/issues/21))


## 0.1.11

### Bugs Squashed

- missing webbrowser import ([#20](https://github.com/fastai/ghapi/issues/20))


## 0.1.10

- Add `load_sample_events`, which loads a file of 1000 sample public events


## 0.1.8

### New Features

- add `fetch_events` ([#19](https://github.com/fastai/ghapi/issues/19))


## 0.1.7

### New Features

- parallel `pages` ([#18](https://github.com/fastai/ghapi/issues/18))
- add `GhDeviceAuth` ([#15](https://github.com/fastai/ghapi/issues/15))
- add `date2gh` ([#14](https://github.com/fastai/ghapi/issues/14))


## 0.1.6

### New Features

- add `paged` ([#13](https://github.com/fastai/ghapi/issues/13))
- add `gh_date` ([#12](https://github.com/fastai/ghapi/issues/12))


## 0.1.1

### New Features

- add `list_tags` and `list_branches` ([#2](https://github.com/fastai/ghapi/issues/2))

### Bugs Squashed

- `GhApi` pickle recursion error ([#3](https://github.com/fastai/ghapi/issues/3))


## 0.1.0

- First release with full API coverage
