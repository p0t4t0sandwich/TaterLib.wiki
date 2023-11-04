Welcome to the TaterLib wiki!

Interested in the project? Check out [this wiki entry](https://github.com/p0t4t0sandwich/TaterLib/wiki/General-Background-for-Working-on-Cross%E2%80%90API-Projects).

## Getting Started

In general, it's suggested to use Gradle in multi-API projects, as most mod tooling is built around Gradle plugins.

## Adding TaterLib as a Dependency

```gradle
repositories {
    maven {
        name = "NeuralNexus"
        url = "https://maven.neuralnexus.dev/repository/releases/"
    }
}

dependencies {
    implementation "dev.neuralnexus:TaterLib:<mcversion>-<version>"
}
```

## Template

Here's a [repo](https://github.com/p0t4t0sandwich/ExampleTaterLibPlugin) that contains a basic plugin that utilizes TaterLib, it has all the entry points laud out and needs minimal refactoring to start a project (check the readme for instructions).