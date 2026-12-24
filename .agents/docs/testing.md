# Testing

- JUnit 6 with Hamcrest: use `assertThat(actual, matcher)`, not `assertEquals` or `assertTrue`; `assertThrows` is fine for exceptions.
- Mock with Mockito.
- Name tests with `@DisplayName`.
- Keep `schemacrawler-testdb` and `schemacrawler-test-utility` in `test` scope.

## In This Repository

Each plugin has these tests in `src/test/java/schemacrawler/integration/test/`:

| Test class | Purpose |
|------------|---------|
| `CommandLineHelpTest` | Checks `--help` output against `src/test/resources/command_line_help_output/` |
| `BundledDistributionTest` | Checks registration through `DatabaseConnectorRegistry` |
