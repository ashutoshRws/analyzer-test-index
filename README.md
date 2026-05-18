# analyzer-test-index

Catalog of language-detection fixture repositories for analyzer manual URL testing.

## Repositories

| Language | Repository | Primary expected |
|----------|------------|------------------|
| JavaScript | [analyzer-test-javascript](https://github.com/ashutoshRws/analyzer-test-javascript) | JavaScript |
| TypeScript | [analyzer-test-typescript](https://github.com/ashutoshRws/analyzer-test-typescript) | TypeScript |
| Python | [analyzer-test-python](https://github.com/ashutoshRws/analyzer-test-python) | Python |
| Java | [analyzer-test-java](https://github.com/ashutoshRws/analyzer-test-java) | Java |
| Kotlin | [analyzer-test-kotlin](https://github.com/ashutoshRws/analyzer-test-kotlin) | Kotlin |
| C# | [analyzer-test-csharp](https://github.com/ashutoshRws/analyzer-test-csharp) | C# |
| Go | [analyzer-test-go](https://github.com/ashutoshRws/analyzer-test-go) | Go |
| Ruby | [analyzer-test-ruby](https://github.com/ashutoshRws/analyzer-test-ruby) | Ruby |
| PHP | [analyzer-test-php](https://github.com/ashutoshRws/analyzer-test-php) | PHP |
| Rust | [analyzer-test-rust](https://github.com/ashutoshRws/analyzer-test-rust) | Rust |
| Swift | [analyzer-test-swift](https://github.com/ashutoshRws/analyzer-test-swift) | Swift |
| C++ | [analyzer-test-cpp](https://github.com/ashutoshRws/analyzer-test-cpp) | C++ |

Replace `ashutoshRws` in links after publishing (or run `scripts\update-matrix-urls.ps1` on the harness workspace).

## How to test

1. Open your analyzer UI and paste a repository URL.
2. Wait for the scan to complete.
3. Record results in the harness `docs/TEST_MATRIX.md` and `results/*.csv`.

## Contract

All fixture repos follow the same structure: manifest file, `src/` with ≥3 source files, `tests/`, config YAML/XML, and README **Expected analyzer behavior** section.
