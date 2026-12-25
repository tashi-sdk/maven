# Tashi for Android

Let users import playlists from other music services into your app.

This is the Maven repository served at https://maven.transfermusic.art.

## Install

Requires `minSdk` 24+, Java 17 and Android Gradle Plugin 8.x. The SDK embeds a Flutter module, so your app cannot already include one.

SDK 0.9.0 adds about 13 MB to the download and 31 MB to the installed app. Measured on an empty Release app without Flutter using the arm64-v8a device split (API 34, xxhdpi). A universal APK is larger.

Add the repositories in `settings.gradle.kts`.

```kotlin
dependencyResolutionManagement {
	repositories {
		google()
		mavenCentral()
		maven { url = uri("https://maven.transfermusic.art") }
		maven { url = uri("https://storage.googleapis.com/download.flutter.io") }
	}
}
```

Add the dependency in your app’s `build.gradle.kts`.

```kotlin
dependencies {
	implementation("art.tashi:tashi-sdk:0.9.0")
}
```

## Open the transfer screen

Replace the placeholder with your dashboard test key. Call `openTransfer(this)` from an Activity.

```kotlin
import android.app.Activity
import art.tashi.sdk.*

fun openTransfer(activity: Activity): Boolean {
	val config = TashiConfiguration.build("tm_pk_test_…") {
		tokenProvider { reply -> reply.onToken("test_user_1") }
		analyticsReceiver(object : TashiAnalyticsReceiver {
			override fun onEvent(event: TashiEvent) {
				when (event.name) {
					TashiEvent.Name.TRACKS_ADDED -> println("Add step finished")
					TashiEvent.Name.CANCELLED -> println("Transfer cancelled")
					TashiEvent.Name.FAILED -> println("Transfer failed")
				}
			}
		})
	}
	return TashiTransfer.launch(activity, config)
}
```

A test key (`tm_pk_test_…`) selects the sandbox with mock services. For production, register your `applicationId`, use a live key (`tm_pk_live_…`) and pass the signed-in user’s current access token for your service to `reply.onToken` on each request. Keep secret keys on your server.

[Full docs](https://partners.transfermusic.art/docs/sdk-android.html) · [Dashboard sign-in](https://partners.transfermusic.art/dashboard/sign-in.html) · [License](art/tashi/tashi-sdk/0.9.0/LICENSE) · [Release notes](https://github.com/tashi-sdk/tashi-ios/releases/tag/0.9.0)
