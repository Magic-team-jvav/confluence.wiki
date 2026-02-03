# Gradle Configuration for Developers

### Setting Up the Development Environment
This guide provides a comprehensive walkthrough for setting up your development workspace to work with **Magic Team** mods and their associated dependencies.

---

### 1. Configure Repositories
Add the necessary Maven repositories to your `build.gradle` file. This ensures Gradle can locate the required artifacts. We recommend including the CurseMaven filter to optimize dependency resolution.

```gradle
repositories {
    // Curios API Repository
    maven {
        name = "Illusive Soulworks Maven"
        url = "[https://maven.theillusivec4.top/](https://maven.theillusivec4.top/)"
    }
    // Magic Team Official Releases
    maven {
        name = "MagicTeam Maven Releases"
        url = "[https://maven.confluence.ink/releases](https://maven.confluence.ink/releases)"
    }
    // Magic Team Development Snapshots
    maven {
        name = "MagicTeam Maven Snapshots"
        url = "[https://maven.confluence.ink/snapshots](https://maven.confluence.ink/snapshots)"
    }
    // CurseMaven (Required if fetching specific dependencies from CurseForge)
    maven {
        url = "[https://www.cursemaven.com](https://www.cursemaven.com)"
        content {
            includeGroup "curse.maven"
        }
    }
}

```

### 2. Add Core Dependencies

Add the core libraries to your `dependencies` block. We disable transitive dependencies for the main mod to prevent version conflicts and maintain a clean dependency tree.

```gradle
dependencies {
    // Core API dependency
    implementation "top.theillusivec4.curios:curios-neoforge:${curios_version}"
    
    // Confluence Magic Library
    implementation "org.confluence.lib:Confluence-Magic-Lib:${confluence_lib_version}"

    // Main Mod (Transitive dependencies disabled for manual control)
    implementation ("org.confluence.mod:ConfluenceOtherworld:${confluence_version}") {
        transitive = false
    }
}

```

### 3. Add Submodule Dependencies

Since `TerraCurio` and `TerraEntity` are submodules of `ConfluenceOtherworld`, use `compileOnly`. This allows you to use their APIs during development without duplicating them in the runtime environment.

```gradle
dependencies {
    // Submodule APIs (Provided by ConfluenceOtherworld at runtime)
    compileOnly "org.confluence:TerraCurio:${terra_curio_version}"
    compileOnly "org.confluence:TerraEntity:${terra_entity_version}"
}

```

---

### 📝 Note

**About repository sources:**

* `TerraCurio` & `TerraEntity` use the existing `magicTeam MavenReleases` repository.
* `curse.maven` dependencies require the CurseMaven repository.
* The `content { includeGroup "curse.maven" }` configuration optimizes resolution by limiting the repository to specific artifacts.

**About transitive dependencies:**

* The `transitive = false` setting for `ConfluenceOtherworld` means it won't pull its own dependencies automatically, giving you total control over the dependency tree.

---

### 4. Define Versions (gradle.properties)

Set up the version mappings in your `gradle.properties` file located in the same directory as your `build.gradle`:

```properties
# Dependency Versions
curios_version=9.5.1+1.21.1
confluence_lib_version=0.0.2f-SNAPSHOT
confluence_version=1.2.0-beta-251102
terra_curio_version=1.1.2
terra_entity_version=1.2.0

```

### ⚠️ Required Steps After Changes

Whenever you modify these settings, you **must** perform the following:

1. **Refresh Gradle**: Click the **"Reload All Gradle Projects"** icon in your IDE.
2. **Regenerate Run Configurations**: Run the following command in your terminal to ensure the environment recognizes the new dependencies:
* **IntelliJ**: `./gradlew genIntellijRuns`
* **Eclipse**: `./gradlew genEclipseRuns`
```