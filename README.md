# analyzer-test-index

Catalog of language-detection fixture repositories for analyzer manual URL testing.

## Repositories

| Language | Repository | Primary expected |
|----------|------------|------------------|
| JavaScript | `analyzer-test-javascript` | JavaScript |
| TypeScript | `analyzer-test-typescript` | TypeScript |
| Python | `analyzer-test-python` | Python |
| Java | `analyzer-test-java` | Java |
| Kotlin | `analyzer-test-kotlin` | Kotlin |
| C# | `analyzer-test-csharp` | C# |
| Go | `analyzer-test-go` | Go |
| Ruby | `analyzer-test-ruby` | Ruby |
| PHP | `analyzer-test-php` | PHP |
| Rust | `analyzer-test-rust` | Rust |
| Swift | `analyzer-test-swift` | Swift |
| C++ | `analyzer-test-cpp` | C++ |

Replace `YOUR_GITHUB_ORG` in URLs after publishing:

```
https://github.com/YOUR_GITHUB_ORG/analyzer-test-<language>
```

## How to test

1. Open your analyzer UI and paste a repository URL.
2. Wait for the scan to complete.
3. Record results in the harness [TEST_MATRIX.md](https://github.com/YOUR_GITHUB_ORG/analyzer-test-harness/blob/main/docs/TEST_MATRIX.md) (local workspace `docs/TEST_MATRIX.md`).

## Contract

All fixture repos follow [LANGUAGE_CONTRACT.md](../docs/LANGUAGE_CONTRACT.md).
