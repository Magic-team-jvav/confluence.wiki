# Maven Configuration for Developers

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
    maven {
        url = "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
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

### Additional Module Dependencies

If you need to use other submodules, you can add the following dependencies:

```gradle
dependencies {
    // For modules from Confluence maven (uses existing magicTeam MavenReleases)
    compileOnly "org.confluence:TerraCurio:${terra_curio_version}"
    
    // For modules from CurseForge maven (requires the cursemaven repository)
    compileOnly "curse.maven:terra-entity-1173196:6878178"
}
```

### Note

**About repository sources:**

- `TerraCurio` uses the existing `magicTeam MavenReleases` repository, so no additional repository configuration is needed
- `curse.maven` dependencies require the CurseMaven repository to be added to your repositories block
- The `content { includeGroup "curse.maven" }` configuration optimizes dependency resolution by limiting this repository to only serve curse.maven artifacts

**About transitive dependencies:**

The `transitive = false` setting for ConfluenceOtherworld means that this dependency will not include its own dependencies automatically. This gives you more control over the dependency tree and can help avoid version conflicts.

### Remember to regenerate the run configurations after changing the settings.

### Select versions

If you followed the steps above, `${curios_version}`, `${confluence_lib_version}`, and `${confluence_version}` should be defined so that they are replaced by the specific versions that you want to use. These properties can be set up by including mappings in the `gradle.properties` file located in the same directory as the `build.gradle` file.

Please check the respective maven repositories or project pages for available versions.

### Example in gradle.properties:

```properties
# Dependency versions
curios_version=9.5.1+1.21.1
confluence_lib_version=0.0.2f-SNAPSHOT
confluence_version=1.2.0-beta-251102
terra_curio_version=1.1.2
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
    maven {
        url = "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    implementation "top.theillusivec4.curios:curios-neoforge:${curios_version}"
    implementation "org.confluence.lib:Confluence-Magic-Lib:${confluence_lib_version}"
    implementation ("org.confluence.mod:ConfluenceOtherworld:${confluence_version}") {
        transitive = false
    }
    
    // Additional module dependencies
    compileOnly "org.confluence:TerraCurio:${terra_curio_version}"
    compileOnly "curse.maven:terra-entity-1173196:6878178"
}
```