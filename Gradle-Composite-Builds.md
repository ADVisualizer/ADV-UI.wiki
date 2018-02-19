**Idee**: Einzelne "Projekte/Module" pro Modul und Core Framework.

**Lösung**: Gradle Modules mit eigenen src-folder und dependecies.

# Exampels
settings.gradle
```gradle
rootProject.name = 'ADVisualizer'
// if (file('module-graphs').exists()) {
includeBuild 'module-graphs'
includeBuild 'module-recursion'
```
build.gradle
```gradle
dependencies {
    compile project('adv-core')
}
```

# Links
- [Multi-Repo](https://www.youtube.com/watch?v=klk2W02wJ0o)
- [Doku Composite Builds](https://docs.gradle.org/current/userguide/composite_builds.html)
