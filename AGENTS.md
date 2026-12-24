# AGENTS.md — SchemaCrawler-Database-Plugins

Database connectors for SchemaCrawler that are not bundled in the main distribution; JDBC drivers are not provided and must be added to the classpath.

## Build

Run `mvn clean verify`.

## Working Rules

- State assumptions. If the request is unclear or has several readings, ask. Say so if there is a simpler approach.
- Write the minimum code that solves the problem: no unrequested features, abstractions, configurability or handling of impossible cases.
- Change only what the request needs, in the existing style. Remove what your change orphans; mention other dead code without deleting it.
- Define how you will check success (usually a test), state a brief plan for multi-step work, and verify before finishing.

## Always

- Never use `var`; declare the actual Java type.
- Import classes instead of using fully qualified names, unless two names clash in the file.
- Format Java with Google Java style.
- In Markdown, keep each paragraph on a single line.

## More

- [Writing plugins](.agents/docs/plugins.md): available plugins, structure, adding one
- [Java style](.agents/docs/java-style.md): code conventions
- [Testing](.agents/docs/testing.md): frameworks and standard tests
