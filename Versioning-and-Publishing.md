# Versioning

We adhere to [Semantic Versioning](https://semver.org/) conventions while versioning our library.


# Publishing

### C#
Our artifacts are published into [NuGet repository](https://www.nuget.org/packages/TrueLayer.Signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main`. A new version will be automatically published to NuGet.

### Go
Our artifacts are published into [Go packages](https://pkg.go.dev/github.com/Truelayer/truelayer-signing/go). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main` and then create a tag on that commit with the format `go/v<version>` following [semantic versioning](https://semver.org/) conventions. A new version will be automatically published to Go packages.

### Java
Our artifacts are published into [Nexus Sonatype OSS repository](https://search.maven.org/artifact/com.truelayer/truelayer-signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main`. A new version will be automatically published to the main Sonatype repository and streamed to Maven Central.

### PHP
Our artifacts are published into [Packagist](https://packagist.org/packages/truelayer/signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main` and then create a tag on that commit with the format `php/v<version>` following [semantic versioning](https://semver.org/) conventions. A new version will be automatically published to Packagist.

### Python
Our artifacts are published into [PyPi repository](https://pypi.org/project/truelayer-signing/). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main`. A new version will be automatically published to PyPi.

### Rust
Our artifacts are published into [crates.io repository](https://crates.io/crates/truelayer-signing).

To release a new version you need to merge your PR into `main` and then [follow this guide](https://app.getguru.com/card/ceEbeqAi/Opensourcing-Rust-crates).

