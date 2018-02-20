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

# Multi Project
- [Basics](https://rominirani.com/gradle-tutorial-part-1-installation-setup-2ea77729fc8c)
- [Java Project](https://rominirani.com/gradle-tutorial-part-2-java-projects-5aaf99368018)
- [Multiple Java Project](https://rominirani.com/gradle-tutorial-part-3-multiple-java-projects-5b1c4d1fbd8d)

