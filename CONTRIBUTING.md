# Contributing to ROL

## Code formatting

ROL's C++ sources (`*.hpp`, `*.cpp`, `*.h`) are formatted with
[clang-format](https://clang.llvm.org/docs/ClangFormat.html), using the style
in [`.clang-format`](.clang-format). The `clang-format` check runs on every pull
request to `develop` and fails if any file differs from what clang-format
produces; its log shows the changes needed.

Different clang-format versions format code differently, so use the version CI
uses, which is pinned in
[`.github/workflows/clang-format.yml`](.github/workflows/clang-format.yml).
It is available from PyPI:

```bash
pip install clang-format==23.1.5
```

The package also installs `git-clang-format`, used below. Installing it in a
virtual environment or with `pipx` keeps it apart from any other clang-format
on your system; if your editor formats code, point it at this binary.

To format only the lines your branch changes relative to `develop`:

```bash
git clang-format origin/develop
```

To format every file, as CI checks:

```bash
git ls-files -z '*.hpp' '*.cpp' '*.h' | xargs -0 clang-format -i
```

Files listed in [`.clang-format-ignore`](.clang-format-ignore) are third-party
code and are not formatted.

Where hand formatting matters, such as a table of coefficients, you can turn
formatting off for a region. Use this sparingly:

```cpp
// clang-format off
const double weights[] = { 0.2369268851, 0.4786286705, 0.5688888889,
                           0.4786286705, 0.2369268851 };
// clang-format on
```
