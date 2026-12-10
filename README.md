# extension-test

> [!IMPORTANT]
> **Cryptography: what this extension uses, and where**
>
> - **[Cryptography](contract/cryptography.md)**: every algorithm, protocol, key and certificate.
> - **[Cryptographic bill of materials (CBOM)](contract/cbom.cdx.json)**: the same facts in machine-readable form (CycloneDX 1.6).

The official unit testing library for Silica. It gives `*_test.silica` programs typed checks
(`equal_int64`, `ok_string`, `equal_list_atom`, ...), named groups, and a report that names
every failure with the values involved and returns the `:ok` that `silica test` looks for.

```silica
use calc;
use test;

fn main() -> atom {
    sequence proc[mem(normal)]
        checks: List[(int64, int64, string), mem(normal)] <- [
            test@equal_int64("add", calc@add(2, 3), 5),
            test@ok_int64("safe_div", calc@safe_div(17, 5), 3),
            test@refused_int64("safe_div by zero", calc@safe_div(1, 0))
        ]
    produces
        pure test@report("calc", checks)
    end
}
```

Had the test expected `safe_div(17, 5)` to be 4, it would report:

```console
$ silica test .
FAIL calc_test.silica (exit 26, wanted 2 for :ok)
     calc: 2 passed, 1 failed
     FAIL safe_div: got (true, 3), want (true, 4)
```

[`SPEC.md`](SPEC.md) is the full reference: every check, its exact failure line, and the
mistakes to avoid. It ships in the release, so it is at `ext/test/SPEC.md` in every project
that installs the library.

## Install

```bash
silica install test        # the latest release, into ./ext/test/
```

`silica test` finds the module in `ext/`, and `silica build` / `silica run` leave it out of
your program, since only tests use it. A CLI from before that rule (silica-cli PR #17) needs
the module linked beside your tests (SPEC.md §1.4.2):

```bash
ln -s ext/test/test.silica test.silica
```

## What is here

| Path | What it is |
|------|------------|
| [`src/test.silica`](src/test.silica) | The library: the `test` module |
| [`src/test_test.silica`](src/test_test.silica) | Its own tests, written with it: every check on a passing and a failing case, with the exact failure line |
| [`SPEC.md`](SPEC.md) | The specification users and AI agents read |
| [`silica.bom`](silica.bom) | The bill of materials: name, version, compilers and targets, exported modules |
| [`contract/`](contract) | What cryptography the extension uses: the CBOM (`cbom.cdx.json`) and its readable view (`cryptography.md`). Both ship in the release |
| [`examples/calculator/`](examples/calculator) | A project with its own module and a test written with this library |
| [`tools/package.sh`](tools/package.sh) | Builds the release zip from `silica.bom` |
| [`tools/check_cbom.py`](tools/check_cbom.py) | Checks that the CBOM is well formed and agrees with the source |
| [`.github/workflows/release.yml`](.github/workflows/release.yml) | Tests on every platform, then releases each merge into `main` |

## Develop

```bash
silica test src                  # the library's own tests
tools/package.sh                 # dist/test.zip, as the release builds it
python3 -I tools/check_cbom.py   # the CBOM is well formed and agrees with the source

cd examples/calculator           # try the zip the way a user would
silica install ../../dist/test.zip
silica run .
```

A change to a check's failure line is a breaking change (SPEC.md §10.2): update the line in
`src/test_test.silica` and in SPEC.md §4 together.

## Release

Every merge into `main` that passes the tests is released by the
[Build and release](.github/workflows/release.yml) workflow, as `vX.Y.Z`:

- **`test.zip`**: `test.silica`, `SPEC.md`, `silica.bom` and the CBOM with the release version
  written in, `contract/cryptography.md`, `README.md` and `LICENSE`. `silica install test`
  downloads it into a project's `ext/test/`.
- **`SPEC.md`**, on its own.

Each release bumps the patch number of the newest tag. To start a new minor or major version,
raise `version` in `silica.bom`; the next release takes it.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
