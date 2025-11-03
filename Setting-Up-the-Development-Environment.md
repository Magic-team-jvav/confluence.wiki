# Maven Configuration for Developers

## Version: 1.21.x

### Setting Up the Development Environment
A tutorial on how to set up your development workspace to work with Confluence Magic mods and dependencies.

### Set up your build script

### Add repositories

First, add the repositories hosting the required dependencies by adding the following to your build script's repositories block:

```gradle
repositories {
    maven {
        name = "Illusive Soulworks maven"
        url = "https://maven.theillusivec4.top/"
    }
    maven {
        name = "magicTeam MavenReleases"
        url = "https://maven.confluence.ink/releases"
    }
    maven {
        name = "magicTeam MavenSnapshots"
        url = "https://maven.confluence.ink/snapshots"
    }
}
```

### Add dependencies

Secondly, add the required dependencies to your build script's dependencies block:

```gradle
dependencies {
    implementation "top.theillusivec4.curios:curios-neoforge:${curios_version}"
    implementation "org.confluence.lib:Confluence-Magic-Lib:${confluence_lib_version}"
    implementation ("org.confluence.mod:ConfluenceOtherworld:${confluence_version}") {
        transitive = false
    }
}
```

### Note

**About transitive dependencies:**

The `transitive = false` setting for ConfluenceOtherworld means that this dependency will not include its own dependencies automatically. This gives you more control over the dependency tree and can help avoid version conflicts.

### Remember to regenerate the run configurations after changing the settings.

### Select versions

If you followed the steps above, `${curios_version}`, `${confluence_lib_version}`, and `${confluence_version}` should be defined so that they are replaced by the specific versions that you want to use. These properties can be set up by including mappings in the `gradle.properties` file located in the same directory as the `build.gradle` file.

Please check the respective maven repositories or project pages for available versions.

### Example in gradle.properties:

```properties
# Dependency versions
curios_version=1.21-7.3.5
confluence_lib_version=1.0.0
confluence_version=1.21-1.0.0
```

### Complete repositories and dependencies example:

```gradle
repositories {
    maven {
        name = "Illusive Soulworks maven"
        url = "https://maven.theillusivec4.top/"
    }
    maven {
        name = "magicTeam MavenReleases"
        url = "https://maven.confluence.ink/releases"
    }
    maven {
        name = "magicTeam MavenSnapshots"
        url = "https://maven.confluence.ink/snapshots"
    }
}

dependencies {
    implementation "top.theillusivec4.curios:curios-neoforge:${curios_version}"
    implementation "org.confluence.lib:Confluence-Magic-Lib:${confluence_lib_version}"
    implementation ("org.confluence.mod:ConfluenceOtherworld:${confluence_version}") {
        transitive = false
    }
}
```