# MindooDB for Android

MindooDB is a database that people share: documents and files that are on the device, work without a connection, and sync with others
through a server that cannot read them. This package has all of it for Android, with its own small library inside. No other
program has to run on the device, and no account with anybody is needed.

> **Early version.** Version 0.0.9 is for trying it out. Names may still change.

MindooDB has the [Apache License 2.0](LICENSE): apps with it can be sold, and need not be open. `THIRD-PARTY.txt` has the licences of what is
built in, such as SQLCipher. Apps have to show these to people, usually on a page "Licences".

## Add it to an app

Android 8 (API level 26) or later, Kotlin 2.3 with the plugin for `kotlinx.serialization`. The repository is a Maven repository
in the directory `maven`. Clone it next to your app, or add it as a submodule:

```sh
git submodule add https://github.com/klehmann/mindoodb-sdk-android mindoodb
```

```kotlin
// settings.gradle.kts
dependencyResolutionManagement { repositories { google(); mavenCentral(); maven(uri("mindoodb/maven")) } }

// app/build.gradle.kts
plugins { id("org.jetbrains.kotlin.plugin.serialization") }
dependencies { implementation("de.mindoo:mindoodb:0.0.9") }
```

## First steps

```kotlin
import de.mindoo.mindoodb.*
import kotlinx.serialization.Serializable

@Serializable data class Item(val title: String, val done: Boolean = false)

val directory = File(filesDir, "team")
val team = if (Tenant.exists(directory)) Tenant.open(directory, password)
    else Tenant.create(directory, "Our shopping", "Anna Smith/Acme", password)

val list = team["shopping"]
list.create(Item("Milk"))
list.observe<Item>(sortBy = listOf(Sort.ascending("title"))).collect { println(it.size) }   // now and after every change
```

**[The guide](GUIDE.md)** goes on from here: a list in Compose, a second person, sync, search, views, files, drafts, history, agents.

## The example

`example` is a small notes app in Jetpack Compose: it makes a tenant, or joins one with an invitation, syncs, and approves other devices of
the same person. The password is protected by the keystore. Open the directory in Android Studio, or:

```sh
cd example && ./gradlew installDebug
```

## When an app crashes

An error inside of the library names its place in the source and comes to the app as an exception. Something worse, such as too little memory, ends the
app, and the report of Android has only addresses of this library. The files that turn them into functions and lines are
`mindoodb-android-0.0.9-native-debug-symbols.zip` at the [release](https://github.com/klehmann/mindoodb-sdk-android/releases/tag/0.0.9): upload it for the version of your app in
the Play Console (App bundle explorer › Downloads › Native debug symbols), or ask for
one address: `llvm-symbolizer --obj=arm64-v8a/libmindoodb_ffi.so 0x11c520c`, a tool of the NDK.

## Good to know

- The data is in the directory you name, as SQLite with SQLCipher. The password protects the private keys, from which the keys of
  the databases come. [Where it is, the format, another password, backups](GUIDE.md#your-data-on-the-device).
- The library has about 20 to 33 MB for each kind of processor. In the Play Store an app bundle brings each phone only its own.
  To leave one out, set `ndk { abiFilters += "arm64-v8a" }`.
- Everything is a suspending function or a `Flow` and does its work on other threads. Nothing blocks the screen.
- What R8 must keep is in the package, so there is nothing to add for a small app.
- The libraries are ready for memory pages of 16 KB.
