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

## Getting Started

Follow this [guide](https://github.com/p0t4t0sandwich/TaterLib/wiki/Getting-Started) to get started working with cross-API and cross-version plugin/mods!