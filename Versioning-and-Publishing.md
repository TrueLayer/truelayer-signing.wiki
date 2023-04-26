# Versioning

We adhere to [Semantic Versioning](https://semver.org/) conventions while versioning our library.


# Publishing

### C#
Our artifacts are published into [NuGet repository](https://www.nuget.org/packages/TrueLayer.Signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to [update the version in `truelayer-signing.csproj`](https://github.com/TrueLayer/truelayer-signing/blob/15c30b2c21f0ea469921a70b4a50b1ba6642184c/csharp/src/truelayer-signing.csproj#L3) and then merge your PR into `main`. A new version will be automatically published to NuGet.

### Go
Our artifacts are published into [Go packages](https://pkg.go.dev/github.com/Truelayer/truelayer-signing/go). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main` and then create a tag on that commit with the format `go/v<version>` following [semantic versioning](https://semver.org/) conventions. A new version will be automatically published to Go packages.

### Java
Our artifacts are published into [Nexus Sonatype OSS repository](https://search.maven.org/artifact/com.truelayer/truelayer-signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to [update the version in `gradle.properties`](https://github.com/TrueLayer/truelayer-signing/blob/15c30b2c21f0ea469921a70b4a50b1ba6642184c/java/gradle.properties#L3) and then merge your PR into `main`. A new version will be automatically published to the main Sonatype repository and streamed to Maven Central.

### NodeJS
Our artifacts are published into [npm registry](https://www.npmjs.com/package/truelayer-signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main` and then create a tag on that commit with the format `nodejs/v<version>` following [semantic versioning](https://semver.org/) conventions. A new version will be automatically published to npm.

### PHP
Our artifacts are published into [Packagist](https://packagist.org/packages/truelayer/signing). Releases are managed via Github Workflow included in this repository.

To release a new version you need to merge your PR into `main` and then create a tag on that commit with the format `php/v<version>` following [semantic versioning](https://semver.org/) conventions. A new version will be automatically published to Packagist.

### Python
Our artifacts are published into [PyPi repository](https://pypi.org/project/truelayer-signing/). Releases are managed via Github Workflow included in this repository.

To release a new version you need to [update the version in `pyproject.toml`](https://github.com/TrueLayer/truelayer-signing/blob/15c30b2c21f0ea469921a70b4a50b1ba6642184c/python/pyproject.toml#L3) and then merge your PR into `main`. A new version will be automatically published to PyPi.

### Rust
Our artifacts are published into [crates.io repository](https://crates.io/crates/truelayer-signing).

To release a new version you need to [update the version in `Cargo.toml`](https://github.com/TrueLayer/truelayer-signing/blob/15c30b2c21f0ea469921a70b4a50b1ba6642184c/rust/Cargo.toml#L3) merge your PR into `main` and then [follow this guide](https://www.notion.so/truelayer/Open-sourcing-Rust-crates-6ad52853771e4bef9954703eadf16ee0?pvs=4#ee4e5e724b284377bc159a210c881bfb).

