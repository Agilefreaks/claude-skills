# Version-lookup sources

When resolving dependency versions, resolve the **latest stable** version for each library. **Skip alpha / beta / rc / SNAPSHOT releases** unless the user explicitly opted into pre-release for that specific library. Resolve anything published as a Maven artifact or Gradle plugin with the command below the table. The pages in the table are for release notes, compatibility questions, and whatever the command can't answer.

| Library family | Primary source | Notes |
|---|---|---|
| AGP (Android Gradle Plugin) | `https://developer.android.com/build/releases/gradle-plugin` | Or `mvnrepository.com/artifact/com.android.tools.build/gradle` |
| Kotlin | `https://kotlinlang.org/docs/releases.html` | Or `github.com/JetBrains/kotlin/releases` |
| KSP | `https://github.com/google/ksp/releases` | KSP version must match the Kotlin major.minor; format is `<kotlin>-<ksp>` |
| Compose BOM | `https://developer.android.com/jetpack/compose/bom/bom-mapping` | Use the BOM, not individual compose libs |
| AndroidX libraries (core-ktx, lifecycle, activity, navigation3, datastore, room, security-crypto, browser) | `https://developer.android.com/jetpack/androidx/versions` | Each lib has its own page; check release notes for breaking changes |
| Kotlinx (coroutines, serialization, collections-immutable) | `https://github.com/Kotlin/kotlinx.coroutines/releases` etc. | Stable releases only |
| Koin | `https://github.com/InsertKoinIO/koin/releases` | Match `koin-core`, `koin-android`, `koin-androidx-compose`, `koin-test-junit4` to the same version |
| Retrofit / OkHttp | `https://github.com/square/retrofit/releases` / `https://github.com/square/okhttp/releases` | |
| Apollo | `https://github.com/apollographql/apollo-kotlin/releases` | |
| Coil 3 | `https://github.com/coil-kt/coil/releases` | Use the `coil3` artifacts (`io.coil-kt.coil3`) |
| Moshi | `https://github.com/square/moshi/releases` | |
| Firebase BOM | `https://firebase.google.com/support/release-notes/android` | BOM pins all firebase libs |
| google-services / crashlytics plugins | `https://developers.google.com/android/guides/google-services-plugin` / Gradle Plugin Portal | |
| Spotless | `https://github.com/diffplug/spotless/releases` | |
| ktlint | `https://github.com/pinterest/ktlint/releases` | |
| detekt | `https://github.com/detekt/detekt/releases` | |
| Robolectric | `https://github.com/robolectric/robolectric/releases` | Match `robolectric.properties` sdk to the host android version |
| Turbine | `https://github.com/cashapp/turbine/releases` | |
| Mockito-Kotlin | `https://github.com/mockito/mockito-kotlin/releases` | |
| foojay-resolver | Gradle Plugin Portal: `https://plugins.gradle.org/plugin/org.gradle.toolchains.foojay-resolver-convention` | |

**How to resolve:** look up every Maven artifact and Gradle plugin in one command, one URL per library:

```bash
gm=https://dl.google.com/android/maven2 mc=https://repo1.maven.org/maven2 gp=https://plugins.gradle.org/m2
for u in \
  $gm/com/android/tools/build/gradle \
  $mc/io/insert-koin/koin-core \
  $gp/com/diffplug/spotless/com.diffplug.spotless.gradle.plugin
do
  v=$(curl -fsSL -m 20 "$u/maven-metadata.xml" | grep -o '<version>[^<]*' | cut -d'>' -f2 |
      grep -viE 'alpha|beta|rc|snapshot|eap|dev|-M[0-9]' | sort -V | tail -1)
  echo "${u##*/} ${v:-LOOKUP-FAILED}"
done
```

The path is the group with dots as slashes, then the artifact; a plugin's path is its id as slashes, then `<id>.gradle.plugin`. AndroidX, Compose, AGP and Google plugins are on `gm`, most libraries on `mc`, other plugins on `gp`. Use `WebSearch`, then `WebFetch`, for Gradle itself and for any `LOOKUP-FAILED`. Always pin the resolved versions in the catalog — never use `+` or dynamic versions.
