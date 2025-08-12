# 🔌 Trino Configuration & Plugins
This directory contains all configurations for Trino, including both client-side settings to connect to data sources and server-side settings for plugins and catalogs.

## What's Inside?

* **Client Configuration (for connecting to Hadoop/Hive)**:
    * `core-site.xml`: Points Trino to the HDFS NameNode.
    * `hdfs-site.xml`: Provides necessary HDFS client settings.
    * `hive-site.xml`: Allows Trino to connect to the Hive Metastore to discover table information.

* **Server & Plugin Configuration**:
    * **Base Configuration**:
        * `config.properties`, `jvm.config`, `log.properties`: Core Trino server settings.
    * **/catalog/ folder**: Defines the data sources Trino can query.
        * `hive.properties`: Configures the connection to Apache Hive.
        * `hudi.properties`: Configures the connection to Apache Hudi tables.
        * `ignite.properties`: Configures the connection to Apache Ignite.
    * **/plugin/ignite/ folder**: Contains the driver files for the Ignite connector.
        * `trino-ignite-*.jar`
        * `ignite-core-*.jar`
        * `ignite-indexing-*.jar`
