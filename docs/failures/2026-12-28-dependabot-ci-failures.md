# CI red on Dependabot pull requests, and a new Go advisory on main

**Date:** 2026-12-28 · **Status:** open

Found while updating the README. The last runs on `main` are green, but they
date from 2026-10-09. No code was changed here.

## server · govulncheck (#25, #29): also affects main

```
Vulnerability #1: GO-2026-7052  Excessive CPU usage in ReverseProxy when forwarding many trailers
    Found in: golang.org/x/net@v0.60.0             Fixed in: v0.64.0
    Found in: net/http/internal/http2@go1.27.2     Fixed in: go1.27.5
```

**Cause:** a newly published advisory, not the pull requests. `main` pins the
same versions in `server/go.mod`, so its next server run should fail too.
**To do:** `go 1.27.5`, `golang.org/x/net` v0.64.0, then redeploy the server.

## android · Hilt (#28, kotlin group)

```
[Hilt] Provided Metadata instance has version 2.5.0, while maximum supported version is 2.4.0
```

**Cause:** the pull request's Kotlin is newer than Hilt can read.
**To do:** wait for a Hilt release that supports it, then update both together.

## android · checkDebugAarMetadata (#27, androidx group)

```
Dependency 'androidx.compose.foundation:foundation-android:1.13.1' requires ...
compile against version 37.1 or later of the Android APIs.
:core:designsystem is currently compiled against android-37.0.
```

**To do:** raise `compileSdk` to at least 37.1 in the same change.

## e2e · Gradle plugin not resolved (#29)

```
Plugin [id: 'org.gradle.toolchains.foojay-resolver-convention', version: '1.0.0'] was not found
```

**Cause:** not confirmed. The `android` job for the same commit passed, which
points to a temporary plugin repository failure. **To do:** re-run the job.
