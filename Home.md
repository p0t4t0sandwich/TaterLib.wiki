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

## Template?

Currently I don't have a suitable template built yet for new projects, you can find some example project structures/implementations in [TaterComms](https://github.com/p0t4t0sandwich/TaterComms) and [BeeNameGenerator](https://github.com/p0t4t0sandwich/BeeNameGeneratorPlugin/).