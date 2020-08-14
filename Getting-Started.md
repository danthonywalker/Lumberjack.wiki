# 📦 Installation

Lumberjack can be installed like any other Kotlin library via [Gradle](https://gradle.org/). For all proceeding examples, `$VERSION` should be replaced with the latest available version on [Bintray](https://bintray.com/neontech/maven/lumberjack). While it is not recommended to manually install dependencies, raw artifacts can also be found on Bintray.

```kotlin
repositories {
  jcenter()
}

dependencies {
  // Replace $PLATFORM with jvm, js, linuxx64, macosx64, mingwx64, etc.
  implementation("dev.neontech.lumberjack:lumberjack-$PLATFORM:$VERSION")
}
```

### Kotlin Multiplatform

For [Kotlin Mutliplatform](https://kotlinlang.org/docs/reference/multiplatform.html) projects, Lumberjack provides [Gradle Metadata](https://kotlinlang.org/docs/reference/building-mpp-with-gradle.html#metadata-publishing) to resolve individual platforms automatically.

```kotlin
repositories {
  jcenter()
}

kotlin {
  sourceSets {
    val commonMain by getting {
      dependencies {
        // Implementations for jvm, js, etc. automatically resolve
        implementation("dev.neontech.lumberjack:lumberjack:$VERSION")
      }
    }
  }
}
```

Alternatively, implementations may be manually resolved with an explicit `-common` declaration in `commonMain`.

```kotlin
repositories {
  jcenter()
}

kotlin {
  sourceSets {
    val commonMain by getting {
      dependencies {
        implementation("dev.neontech.lumberjack:lumberjack-common:$VERSION")
      }
    }

    val jvmMain by getting {
      dependencies {
        implementation("dev.neontech.lumberjack:lumberjack-jvm:$VERSION")
      }
    }

    // etc.
  }
}
```