# Appdirs

A Pony library for platform-specific user directories (data, config, cache, logs, state, home). A port of Python's [appdirs](https://github.com/ActiveState/appdirs), for Windows, macOS, and Linux/Unix.

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make test                # build + run all tests, build examples
make unit-tests          # unit tests only
make test-one t=TestName # run a single test by name
make clean               # clean build artifacts and dependencies
```
