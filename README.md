# analyzer-test-index

Catalog of language-detection fixture repositories for analyzer manual URL testing.

## Repositories (21 languages)

| Language | Repository | URL |
|----------|------------|-----|
| JavaScript | analyzer-test-javascript | https://github.com/ashutoshRws/analyzer-test-javascript |
| TypeScript | analyzer-test-typescript | https://github.com/ashutoshRws/analyzer-test-typescript |
| Python | analyzer-test-python | https://github.com/ashutoshRws/analyzer-test-python |
| Java | analyzer-test-java | https://github.com/ashutoshRws/analyzer-test-java |
| Kotlin | analyzer-test-kotlin | https://github.com/ashutoshRws/analyzer-test-kotlin |
| C# | analyzer-test-csharp | https://github.com/ashutoshRws/analyzer-test-csharp |
| Go | analyzer-test-go | https://github.com/ashutoshRws/analyzer-test-go |
| Ruby | analyzer-test-ruby | https://github.com/ashutoshRws/analyzer-test-ruby |
| PHP | analyzer-test-php | https://github.com/ashutoshRws/analyzer-test-php |
| Rust | analyzer-test-rust | https://github.com/ashutoshRws/analyzer-test-rust |
| Swift | analyzer-test-swift | https://github.com/ashutoshRws/analyzer-test-swift |
| C++ | analyzer-test-cpp | https://github.com/ashutoshRws/analyzer-test-cpp |
| Scala | analyzer-test-scala | https://github.com/ashutoshRws/analyzer-test-scala |
| Dart | analyzer-test-dart | https://github.com/ashutoshRws/analyzer-test-dart |
| Shell | analyzer-test-shell | https://github.com/ashutoshRws/analyzer-test-shell |
| SQL | analyzer-test-sql | https://github.com/ashutoshRws/analyzer-test-sql |
| Docker | analyzer-test-docker | https://github.com/ashutoshRws/analyzer-test-docker |
| R | analyzer-test-r | https://github.com/ashutoshRws/analyzer-test-r |
| Elixir | analyzer-test-elixir | https://github.com/ashutoshRws/analyzer-test-elixir |
| Groovy | analyzer-test-groovy | https://github.com/ashutoshRws/analyzer-test-groovy |
| Terraform | analyzer-test-terraform | https://github.com/ashutoshRws/analyzer-test-terraform |

## How to test

1. Open your analyzer UI and paste a repository URL.
2. Wait for the scan to complete.
3. Record results in `docs/TEST_MATRIX.md` in your local harness workspace.

## Contract

All fixture repos follow the same structure: manifest file, `src/` with ≥3 source files, `tests/`, config file, and README **Expected analyzer behavior** section.
