# Plugins

| Module | Database |
|--------|----------|
| `schemacrawler-hana` | SAP HANA |
| `schemacrawler-sapiq` | SAP IQ |
| `schemacrawler-timesten` | Oracle TimesTen |
| `schemacrawler-database-plugins-library-bom` | Bill of Materials |

Microsoft Access, Apache Cassandra and Trino are YAML-defined connectors in `schemacrawler-dbconnectors` in the SchemaCrawler repository.

## Adding a Plugin

1. Create `schemacrawler-{dbname}/pom.xml` with parent `us.fatehi:schemacrawler-parent`, and the JDBC driver as a `provided` or `runtime` dependency.
2. Create `{DbName}DatabaseConnector extends DatabaseConnector`, following `HanaDatabaseConnector`: a `DatabaseServerType`, a connection source builder with URL template and default port, a `PluginCommand` with the options, and `DatabaseConnectorOptionsBuilder`.
3. Register it in `src/main/resources/META-INF/services/schemacrawler.tools.databaseconnector.DatabaseConnector`.
4. Optionally add `src/main/resources/{dbname}.information_schema/*.sql` to override metadata queries, and use `withSchemaRetrievalOptionsBuilder()` to replace JDBC retrieval strategies.
5. Add the standard tests (see [testing](testing.md)).
6. Add the module to the root `pom.xml` and, optionally, to the library BOM.
