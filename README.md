# pytest-useblacksmith

A pytest plugin that runs only the tests a change affects.

The first run records what each test depends on. Later runs compare those
dependencies with the current files and skip every test whose dependencies
are unchanged.

## Install

```sh
pip install pytest-useblacksmith
```

Requires Python 3.9 or later and pytest 7.4 or later. pytest loads the
plugin automatically once it is installed.

```sh
pytest    # first run: every test runs and the record is written
pytest    # nothing changed: no test runs
```

To run pytest without the plugin, pass `-p no:blacksmith`.

## What is recorded

For each test, including its fixtures, setup and teardown:

- the functions it called, by file;
- the files it opened for reading;
- the files imported or read by a Python child process it started;
- the installed packages it used, by name and version.

For each test file, the plugin also records the modules it imports and the
`conftest.py` and `__init__.py` files above it.

The record holds paths, test names, test outcomes and hashes. It never
holds file contents.

## Which tests run

- **A change inside a function body** reruns the tests that called that
  function, and the tests that ran after them in the same test file.
- **A comment or formatting change** reruns nothing.
- **Any other change to a file** (an import, a constant, a signature, a new
  function) reruns every test that loaded the file.
- **A test that failed, was skipped or did not run** last time runs again.
- **A new version of an installed package** reruns the tests that used it.
- **A change to the pytest configuration, the installed plugins or the
  Python version** reruns every test.
- **A test file named on the command line** is always collected.
- **With `pytest-cov`**, every test runs.

A test file with no affected tests is not collected. In a collected file,
unaffected tests are deselected.

## Options

| ini option | Command line | Effect |
| --- | --- | --- |
| `blacksmith_run_all_tests` | `--blacksmith-run-all` | Run every test. The record is still written. |
| `blacksmith_isolate` (default `true`) | `--blacksmith-no-isolate` | Run each test file in its own process. See [Isolation](#isolation). |
| `blacksmith_cache_key` | | Keep a separate record per value, for example per matrix leg or feature flag. |
| `blacksmith_dependencies` | | Declare dependencies the plugin cannot see, one `<test glob>: <glob>[, <glob>]` per line. |

```ini
[pytest]
blacksmith_dependencies =
    tests/db/*: migrations/**/*.sql
```

## Isolation

By default, the plugin runs each test file in its own forked process. This
keeps what one file's tests build in memory away from other files' tests,
so the plugin knows exactly what each test depends on.

What this changes:

- A session-scoped fixture is set up once per test file, not once per run.
- A test that ends its process (`os._exit`, a crash) is reported as failed.
  The remaining tests of the file run in a new process.

Isolation is turned off:

- with `--blacksmith-no-isolate` or `blacksmith_isolate = false`;
- on platforms without `fork`, such as Windows;
- with `pytest-cov`, `pytest-rerunfailures`, `pytest-forked`, `--pdb` or
  `--trace`.

Without isolation, a test also depends on everything the tests before it
in the same process called. Selection stays correct, but fewer tests are
skipped.

## Where the record is kept

- **On a Blacksmith runner:** in Blacksmith's record store. There is
  nothing to configure and no cache step to add to the workflow.
- **Anywhere else:** on disk, in `.pytest_cache/blacksmith/`.

If the record store cannot be reached or its record cannot be read, the run
does not fail. The tests that would have been skipped run instead.

## Parallel runs and sharding

**pytest-xdist** works without configuration. Unless you pass `--dist`, the
plugin keeps the tests of a test file on one worker where it can, and
splits a file only to keep workers busy. An explicit `--dist` is respected.

**Sharding** works with `pytest-split`, `pytest-shard`, or a split by test
file. On a Blacksmith runner, the record is kept per test, so:

- the shard count and the split can change from one run to the next;
- a run of one shard, or a `-k` run, leaves the other tests' records as
  they are;
- a test that failed on one shard reruns on whichever shard gets it next.

## Limitations

- Files read by C extensions and by child processes that are not Python
  are not tracked. Declare them with `blacksmith_dependencies`.
- Environment variables are not tracked as dependencies.
- Before Python 3.12, a call answered by `functools.lru_cache` is not
  seen. Only the test that filled the cache depends on the cached function.
- pytest-xdist workers on another machine (`--tx ssh=...`) are not
  supported.

## License

MIT
