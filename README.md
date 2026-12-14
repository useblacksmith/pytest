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
- the directories it listed (`os.listdir`, `os.scandir`, `glob`, `os.walk`,
  `Path.iterdir`), by the names in them;
- the paths it asked about without reading them (`os.path.exists`,
  `os.stat`, `os.access`, `Path.is_file`);
- the files imported or read by a Python child process it started;
- the installed packages it used, by name and version.

For each test file, the plugin also records the modules it imports and the
`conftest.py` and `__init__.py` files above it.

The record holds hashes, test outcomes and times. Every name in it is a
hash salted with the repository's name: each part of a file's path, an
installed package and its version, a test, a function. It never holds file
contents. The run's report says which kind of file made every test run,
not its path; the job's log names the file.

## Which tests run

- **A change inside a function body** reruns the tests that called that
  function, and the tests that ran after them in the same test file.
- **A comment or formatting change** reruns nothing.
- **Any other change to a file** (an import, a constant, a signature, a new
  function) reruns every test that loaded the file.
- **A file added to or removed from a directory** reruns the tests that
  listed the directory. A test that only checked the directory exists does
  not rerun.
  A directory listed before any test file loads (by a root `conftest.py`
  or a plugin) is not recorded, and the files the run itself leaves in a
  directory rerun nothing.
- **A file that appears or disappears** reruns the tests that asked whether
  it exists.
- **A new file Python would import in place of a recorded module** (a
  package of the same name, or the same name earlier on `sys.path`) reruns
  the tests that loaded the module.
- **A test that failed, was skipped or did not run** last time runs again.
- **A new version of an installed package** reruns the tests that used it.
- **A change to the pytest configuration, the installed plugins or the
  Python version** reruns every test.
- **A test file named on the command line** is always collected.
- **With `pytest-cov`**, every test runs.

A test file that is not affected is not collected. One that is runs whole.

## Options

| ini option | Command line | Effect |
| --- | --- | --- |
| `blacksmith_run_all_tests` | `--blacksmith-run-all` | Run every test. The record is still written. |
| `blacksmith_cache_key` | | Keep a separate record per value, for example per matrix leg or feature flag. |
| `blacksmith_dependencies` | | Declare dependencies the plugin cannot see, one `<test glob>: <glob>[, <glob>]` per line. |
| `blacksmith_ignore` | | Globs of files whose changes rerun no test, for example generated files: one per line, relative to the rootdir. |
| `blacksmith_seed` (default `true`) | | On a branch other than the default one, a test with no record on the branch, its base branch or the default branch is skipped on the record of its last run on any other branch, and the run's own records are offered to other branches the same way. `false` turns both off. |

```ini
[pytest]
blacksmith_dependencies =
    tests/db/*: migrations/**/*.sql
```

## What is rerun

The unit is the test file. A change reruns every test of each test file it
affects, and no test of the others. Inside a source file the plugin still
tells functions apart: a change to a function reruns only the test files
whose tests entered it.

Every test file runs in the pytest process (under pytest-xdist, in a
worker). A test file depends on what its own tests ran and read, and on
what the modules it imports loaded. It does not depend on what the test
files before it left in memory: if one test file fills a cache that another
only reads, a change to the code that fills it reruns the first, not the
second. Declare such a dependency with `blacksmith_dependencies`.

`--blacksmith-no-isolate` and `blacksmith_isolate` are still accepted and
do nothing.

## Where the record is kept

- **On a Blacksmith runner:** in Blacksmith's record store. There is
  nothing to configure and no cache step to add to the workflow.
- **Anywhere else:** on disk, in `.pytest_cache/blacksmith/`.

If the record store cannot be reached or its record cannot be read, the run
does not fail. The tests that would have been skipped run instead.

## Parallel runs and sharding

**pytest-xdist** works without configuration. Unless you pass `--dist`, the
plugin leaves the distribution to xdist. A test file whose tests ran on
several workers has one record, of what they ran between them.

**Sharding** works with `pytest-split`, `pytest-shard`, or a split by test
file. On a Blacksmith runner, the record is kept per test file, so:

- the shard count and the split can change from one run to the next;
- a run of one shard, or a `-k` run, leaves the other test files' records
  as they are;
- a test file with a test that failed on one shard reruns on whichever
  shards get its tests next.

A split by test puts the tests of one test file on several shards. Each
shard keeps what its tests of the file ran, and a later run reads them
together.

## Limitations

- Files read by C extensions and by child processes that are not Python
  are not tracked. Declare them with `blacksmith_dependencies`.
- Environment variables are not tracked as dependencies.
- Before Python 3.12, a call answered by `functools.lru_cache` is not
  seen. Only the test that filled the cache depends on the cached function.
- pytest-xdist workers on another machine (`--tx ssh=...`) are not
  supported.

## Issues

Report problems at
[useblacksmith/pytest](https://github.com/useblacksmith/pytest/issues).

## License

MIT
