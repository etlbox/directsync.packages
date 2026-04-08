# ETLBox DirectSync

> 🚀 Learn more about ETLBox Direct Sync, features, and downloads:  
> 👉 https://www.directsync.net

## Product Overview

ETLBox Direct Sync is a Windows desktop application and command line tool that lets users move data reliably between heterogeneous systems with minimal setup. It is built on top of the ETLBox engine, so it scales to very large datasets that do not fit into memory while still being easy to configure through a modern UI. Thanks to ETLBox’s broad connector support (including SQL Server, PostgreSQL, MySQL/MariaDB, Oracle, DB2, Snowflake, SQLite, SAP ASE, and more) and its support for common formats (CSV, Excel, JSON, XML, Parquet), it is particularly well suited for complex migration projects that involve different sources, whether they come from files, databases, or web APIs.

### Core Use Cases

- **Database-to-database synchronization**: Copy or merge data between relational databases (e.g., staging → warehouse, on‑prem → cloud) with configurable mappings and merge strategies.
- **File-to-database loading**: Ingest files such as CSV, Excel, JSON, XML, Parquet or text into a database table, with column mapping, type handling, and validation.
- **Database-to-file export**: Extract data from a database and export it into structured files for downstream processing, sharing, or archival.
- **File-to-file transformations**: Transform and normalize data between different file formats, applying basic transformation rules and column mapping.
- **Automated batch jobs and deployments**: Use the generated configuration with the CLI to run scheduled or containerized jobs (e.g., on Azure, Windows, or Linux).

### High-Level Architecture

- **WinUI desktop application**: A Windows 10+ WinUI front end (`ETLBox.DirectSync`) packaged as an `.msix` that can be distributed via installer or the Microsoft Store.
- **ETL engine layer**: A strongly typed engine (`ETLBox.Engine`) with models such as `SourceInformation`, `TargetInformation`, `ExecuteInformation`, `ExecutionOptions`, and `ExecutionParameter`. It orchestrates ETLBox dataflows for reading, transforming, and writing data.
- **Command line interface**: A CLI project (`ETLBox.Cli`) exposing a `DirectSync` command. It runs an execution based on a JSON configuration file (an `ExecutionParameter` serialized from the UI project).
- **Shared configuration model**: The UI assembles all configuration (source, target, mappings, execution, error handling, deployment) into a single `ExecutionParameter` object. This can be executed directly from the UI or exported as JSON for headless execution.
- **Undo/redo and validation layer**: A reusable undo/redo stack and validation interfaces ensure safe experimentation in the UI while keeping configurations internally consistent.

### User Workflow in the App

- **1. Configure Source**
  - Choose a **source type**: Database, CSV, Excel, JSON, XML, Parquet (and other text-based formats).
  - Provide connection and format-specific options:
    - Database connection (server, database, authentication, query/table).
    - File options (path, encoding, delimiters, sheet names, JSON/XML structures, etc.).
  - The source page uses dedicated option panels per format (e.g., `DbConnectionOptions`, `CsvOptions`, `ExcelOptions`, `JsonOptions`, `XmlOptions`).
  - Validation rules ensure the configuration is complete and consistent before execution.

- **2. Configure Target**
  - Choose a **target type**: Database, JSON, CSV, Excel, XML, Parquet.
  - Configure connection and destination options:
    - Database: connection, table, insert/merge behavior, and other database-specific options.
    - Files: output path, formatting, and file-specific options.
  - Target configuration mirrors the source experience and exposes its own validation state.

- **3. Map & Transform**
  - Define how source columns map to target columns (including renaming and type-safe mappings).
  - Apply **transformation rules** such as:
    - Renaming columns.
    - Distinct selection / de-duplication.
    - Merge behavior (e.g., upsert strategies).
  - The mapping model is integrated into the engine’s `ExecutionParameter`, letting ETLBox build the corresponding dataflow.

- **4. Preview Data**
  - Use the **Data Preview** control to inspect the first N rows (configurable) from the chosen source.
  - A full-featured data grid enables sorting, filtering, grouping, and quick exploration of the sample data.
  - This preview helps validate that connection settings, file parsing, and basic transformations are correct before running a full execution.

- **5. Configure Execution & Error Handling**
  - Set **execution options**, including:
    - Row limits (e.g., test runs on a subset of the data).
    - Optional ETLBox license/feature keys.
  - Configure **error destinations**:
    - Enable or disable error redirection.
    - Choose error file format and location.
    - Enable/disable database type checking.
  - These options are mapped into `ExecutionOptions` and `ErrorDestinationOptions` in the engine layer.

- **6. Deployment & Run Mode**
  - Select a **deployment mode** (e.g., run now vs. prepare for automated deployment).
  - The deployment options view model can:
    - Build an `ExecutionParameter` from the current source, target, mapping, and execution configuration.
    - Serialize this configuration into nicely formatted JSON (`CreateExecutionParameterJson`).
    - Suggest a configuration file name relative to the current project file.
  - From the UI, users can:
    - **Run immediately**: Execute the dataflow directly, with logs streamed into the UI via an `EtlBoxLoggingService`.
    - **Cancel running jobs**: Through the deployment options’ cancellation token support.
    - **Prepare for automation**: Export the configuration and hand it over to the CLI.

### Command Line and Automation

- **CLI command**: The `ETLBox.Cli` project defines a `DirectSync` command:
  - `etlrun DirectSync --config "<path-to-config.json>"`
  - The CLI validates the config path, loads the `ExecutionParameter` JSON, executes the dataflow, and returns an exit code derived from the execution result.
- **Versioning**: A `version` command outputs CLI version information, making it suitable for scripted environments and diagnostics.
- **Deployment scenarios**:
  - Run as a scheduled Windows Task.
  - Run inside CI/CD pipelines.
  - Deploy to Azure (Windows or Linux) or other .NET-capable environments using self-contained executables.
  - Integrate with containerized workloads where configurations are mounted as JSON files.

### Performance Characteristics

- **Streaming ETL engine (ETLBox)**:
  - Data is processed in streaming fashion, so even very large datasets that cannot fit into memory can be handled reliably.
  - ETLBox uses asynchronous, pipeline-based dataflows, allowing simultaneous read/transform/write stages with high throughput.
  - Only the data that is needed is loaded and processed, avoiding unnecessary reads.
- **Scalability**:
  - Configuration models are designed to be agnostic of specific database vendors or file systems, enabling broad connector support.
  - Execution options (such as row limits) support safe dry-runs before scaling to full data volumes.
- **Robustness**:
  - Error redirection and configurable error destinations make it possible to capture problematic rows without failing entire jobs.
  - Validation and undo/redo in the UI minimize the risk of misconfiguration.

### UX and Productivity Features

- **Guided home screen**:
  - A modern home page with step cards for Source, Target, Mapping & Transform, and Execute.
  - Integrated teaching tips and help text that walk new users through the configuration steps.
- **Validation indicators**:
  - Reusable validation icons indicate whether each step (source, target, mapping, execution) is in a valid state.
  - Consolidated validation messages on the execute card clearly show what still needs attention.
- **Undo/redo support**:
  - A dedicated undo/redo stack allows users to experiment with configurations, mappings, and options without fear.
- **Project-based workflow**:
  - Configurations can be saved as project files.
  - The app tracks the current project file name and keeps the UI in sync with project state.

### Typical Scenarios

- **Data migration projects**: Move data from legacy databases or files into new platforms (e.g., cloud data warehouses) with a repeatable configuration.
- **Nightly synchronization**: Keep reporting or analytics databases in sync with transactional systems using scheduled CLI runs.
- **Data onboarding**: Standardize incoming files (CSV, Excel, JSON, XML, Parquet) from partners or customers into internal schemas.
- **Error auditing**: Run large imports with error redirection turned on so that bad rows can be exported for analysis without blocking the entire job.

### Future Potential and Extension Points

- **Additional transformations**:
  - Extend beyond renaming, distinct, and merge options to include expressions, lookups, enrichment from reference tables, and conditional logic.
- **More connectors**:
  - Support additional databases and cloud storage systems as ETLBox grows its adapter set.
- **Templates and wizards**:
  - Provide pre-configured templates (e.g., “CSV → SQL Server”, “Excel → Azure SQL”, “JSON → PostgreSQL”) that reduce setup time further.
- **Monitoring & observability**:
  - Persist execution histories and metrics to support dashboards that show job runtimes, row counts, and error rates over time.
- **Team collaboration & sharing**:
  - Share project and configuration files across teams.
  - Maintain configuration in source control to track changes to data pipelines over time.

ETLBox Direct Sync combines a friendly, guided desktop UI with a powerful, scriptable CLI and a high‑performance ETL engine. This makes it a strong foundation for a professional landing site, documentation portal, and marketing materials describing its capabilities for data engineers, developers, and technically inclined business users.

