# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

## Repository layout

Three **independent Gradle projects** (no root build; each has its own `gradlew`, `gradle.properties` with `version`, `CHANGELOG.md`, and CI workflow in `.github/workflows/`). They are published as Maven artifacts to the SmartGridready Nexus and consumed by each other via Maven coordinates, not project references:

| Project | Artifact | Purpose |
|---|---|---|
| `Specification` | `com.smartgridready:sgr-specification` | JAXB classes generated (xjc plugin) from the XSDs in the sibling `SGrSpecifications` repo. No hand-written sources; bindings in `src/main/xjb/`. |
| `GenDriverAPI` | `com.smartgridready:sgr-driver-api` | Driver SPI interfaces (Modbus, HTTP, messaging, contacts). Drivers live in separate repos (`sgr-driver-j2mod`, `sgr-driver-apachehttp`, `sgr-driver-hivemq`). |
| `CommHandler` | `com.smartgridready:sgr-commhandler` | The communication handler: interprets an EI-XML (external interface description) and maps the generic SGr API onto device-specific Modbus/REST/MQTT/contacts calls. Most work happens here. |

Java 11 source/target (CI uses JDK 11 — don't use newer language/API features).

## Commands

Run from inside the respective project directory (`CommHandler/`, `GenDriverAPI/`, `Specification/`):

```bash
./gradlew clean build                 # compile + unit tests
./gradlew test --tests "com.smartgridready.communicator.rest.SomeTest"            # single class
./gradlew test --tests "com.smartgridready.communicator.rest.SomeTest.someMethod" # single method
./gradlew integrationTest             # CommHandler only: Modbus integration tests (need real hardware, see wago-testsystem.properties)
./gradlew publishToMavenLocal         # make a local build available to other projects
./gradlew javadoc
```

- CommHandler declares the SGr dependencies (`sgr-specification`, `sgr-driver-api`, and the drivers) as version ranges (major version for SGr libs; see `sgrDeps` in `CommHandler/build.gradle`) and resolves release versions by default. To use a snapshot of individual SGr dependencies instead: `./gradlew build -Psnapshots=sgr-driver-api,sgr-driver-modbus` (valid names: `sgr-specification`, `sgr-driver-api`, `sgr-driver-modbus`, `sgr-driver-apachehttp`, `sgr-driver-hivemq`; the snapshot version is derived from the range's lower bound plus `-SNAPSHOT`, e.g. `[2.4, 3.0)` → `2.4-SNAPSHOT`). Only the listed dependencies may resolve to snapshots; all other dependencies are restricted to releases (via a resolution strategy), so snapshots from the snapshot repository or `mavenLocal` do not leak in. Non-SGr dependencies are constrained to their current minor version. `mavenLocal()` is first in the repository list, so `publishToMavenLocal` in a dependency project overrides the remote artifact.
- Building `Specification` requires `SGrSpecifications` cloned next to this repo (`../../SGrSpecifications/SchemaDatabase/SGr` relative to `Specification/`).
- Unit tests exclude `com.smartgridready.communicator.modbus.integrationtest.*`; those run only via `integrationTest`.

## CommHandler architecture

Entry point is `common/api/SGrDeviceBuilder`: takes an EID (path, stream, string or `DeviceFrame`), optional `Properties`, and optional driver factories, then `build()` returns a `GenDeviceApi`. It switches on the EID's interface type to construct one of:

- `modbus/impl/SGrModbusDevice` (+ `SGrModbusGatewayRegistry` for sharing a Modbus TCP gateway / RTU serial port between devices)
- `rest/impl/SGrRestApiDevice` (HTTP, authentication in `rest/http/authentication`)
- `messaging/impl/SGrMessagingDevice` (MQTT etc.; subscriptions, message filtering and caching)
- `contacts/impl/SGrContactsDevice`
- `generic/impl/SGrGenericDevice`

All extend `common/impl/SGrDeviceBase`, which implements the generic read/write-by-(functional profile, data point) API, unit/scaling conversion and the `Value` types in `common/api/values`. Subclasses only resolve profiles/data points and do transport-specific I/O.

Key cross-cutting mechanisms:
- **Driver discovery**: if no factory is passed to the builder, `common/helper/DriverFactoryLoader` uses `java.util.ServiceLoader` to find implementations of the `GenDriverAPI` factory interfaces on the classpath. CommHandler itself has no driver dependency except `testRuntimeOnly`.
- **EID placeholders**: `DeviceDescriptionLoader` replaces `{{key}}` tokens in the EI-XML with values from the supplied `Properties` before JAXB unmarshalling (used for IP addresses, credentials, etc.).
- **Response/request transformation** (REST & messaging): `JsonHelper` supports JMESPath and JSONata expressions defined in the EID for mapping device JSON to/from SGr values.
- **Async API**: `async/` provides `Processor` with `Sequence`/`Parallel` composition of `ReadExec`/`WriteExec` for batched device access (RxJava is also exposed via the API).

## Tests

- Test EIDs and expected JSON fixtures live in `CommHandler/src/test/resources`; `devicedescriptions.yaml` lists EIDs plus their config parameters for parameterized tests. Driver factories are typically mocked with Mockito.
- EID test files' `schemaLocation` points to the sibling `SGrSpecifications` repo via relative path.

## Releases

Each project releases independently via its `gradle.properties` `version` (instructions are in the file header): drop `-SNAPSHOT`, commit, tag (e.g. `commhandler-<version>`), push the tag. CI publishes to Nexus and Javadoc to GitHub Pages on `master` or matching tags. Update the project's `CHANGELOG.md` with changes.
