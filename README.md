# quarkus-vthread-pre-routes
[![CI](https://github.com/lloydmeta/quarkus-vthread-pre-routes/actions/workflows/ci.yaml/badge.svg)](https://github.com/lloydmeta/quarkus-vthread-pre-routes/actions/workflows/ci.yaml)

This is a small project that demonstrates what I described in https://github.com/quarkusio/quarkus/discussions/48263

## What this repo guards

With lazy authentication (`quarkus.http.auth.proactive=false` in `application.properties`) and `@RunOnVirtualThread` on the Quarkus REST resources (`V1Resource`, `GreetingResource`), the following run on a Quarkus-managed virtual thread (`quarkus-virtual-thread-*`), not only the resource method:

* the custom `HttpAuthenticationMechanism` (`MyAuthMechanism`)
* the custom `IdentityProvider` (`MyAuthIdentityProvider`), which does a blocking `Thread.sleep`, either inside or outside `AuthenticationRequestContext.runBlocking` depending on `myauth.identity-provider.use-context-run-blocking` (default `true`)
* the JAX-RS `ContainerRequestFilter` and `ContainerResponseFilter` (`ReqIdRequestFilter`, `ReqIdResponseFilter`)

This behaviour is desired but not documented.  In the [accepted answer](https://github.com/quarkusio/quarkus/discussions/48263#discussioncomment-13388252) a Quarkus security maintainer wrote that it "does look like" the Vert.x handler that offloads to the virtual thread runs early, before Quarkus security components and JAX-RS filters.  The Quarkus [virtual threads guide](https://github.com/quarkusio/quarkus/blob/4.0.2/docs/src/main/asciidoc/virtual-threads.adoc#L467) (4.0.2) does not promise it and refers to filters and interceptors that are "not run on the virtual thread".  Inferred: an upstream change could alter it without a migration note, hence these tests.

Tests (all `@QuarkusTest` classes under `src/test`, run by `./gradlew test` despite the `IT` suffix on some):

* `VirtualThreadAuthIT`: calls the `@Authenticated` endpoint with basic auth and asserts that every log line from the auth mechanism, identity provider and both filters was written on a `quarkus-virtual-thread-*` thread (assertions in `AbstractVirtualThreadAuthIT`).
* `VirtualThreadAuthWithoutRunBlockingIT`: same assertions with `myauth.identity-provider.use-context-run-blocking=false` (`RunBlockingDisabledProfile`), so the identity provider blocks directly on the calling thread.
* `GreetingResourceTest`: the anonymous endpoint returns 200 and at least one resource method log line was written on a `quarkus-virtual-thread-*` thread.

Caveat: the assertions match the thread name, not `Thread.isVirtual()`.  Quarkus names its managed virtual threads with the `quarkus-virtual-thread-` prefix by default, and the prefix is configurable through `quarkus.virtual-threads.name-prefix` ([guide](https://github.com/quarkusio/quarkus/blob/4.0.2/docs/src/main/asciidoc/virtual-threads.adoc#L474)).  Changing that default upstream would turn the tests red without any change in threading.

## Status on Quarkus 4

* Verified on 2026-12-14: on Quarkus 4.0.2 (platform BOM and `io.quarkus` Gradle plugin), which resolves `io.vertx:vertx-core` 5.2.3 (Quarkus 4 moved to Vert.x 5, see the [migration guide](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#upgrade-to-vertx-5)), with Java 25 (Temurin) and Gradle 9.9.4, all 4 tests pass locally and in CI on `main` at `e2c63d1` ([run](https://github.com/lloydmeta/quarkus-vthread-pre-routes/actions/runs/49194838185)).  The behaviour is preserved.
* Verified on 2026-12-14: a manual `quarkusDev` and `curl_loop.sh` run on the same versions logged no errors, and every log line from the classes above was on a `quarkus-virtual-thread-*` thread (sample below).
* The test dependency is `io.quarkus:quarkus-junit`.  The old `io.quarkus:quarkus-junit5` artifact is only a relocation, kept "for now" in Quarkus 4 and due to be dropped in a later 4.x ([migration guide](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#dropped-relocations)).

## Reading CI

CI ([`ci.yaml`](.github/workflows/ci.yaml)) runs `./gradlew clean test integrationTest` on pushes to and pull requests against `main`.  Dependabot opens daily Gradle update PRs, including Quarkus bumps ([`dependabot.yaml`](.github/dependabot.yaml)), and [`dependaflows.yaml`](.github/workflows/dependaflows.yaml) approves them and enables auto-merge.  The `test` job is a required status check on `main` (branch protection, checked through the GitHub API on 2026-12-14), so a red run blocks that auto-merge.

* Green: on the Quarkus version in `build.gradle.kts`, the auth mechanism, identity provider and both filters ran on `quarkus-virtual-thread-*` threads.  The behaviour is preserved.
* Red in `VirtualThreadAuthIT` or `VirtualThreadAuthWithoutRunBlockingIT` with `Expected all threads in <component> to be virtual threads, but found: [...]` or `No logs with thread names found for component: <component>`: the behaviour has probably changed.  The first message lists the thread names that were seen.  Investigate before merging the bump.
* Red in `GreetingResourceTest` with `Expected at least one log entry from a virtual thread. Captured threads: [...]`: the resource method itself no longer ran on a `quarkus-virtual-thread-*` thread, which is the documented `@RunOnVirtualThread` behaviour rather than the undocumented one above.  Investigate before merging the bump.
* Red for any other reason (compilation, dependency resolution, application start-up, unexpected HTTP status): not by itself a signal about the behaviour.  Read the test report that the "Publish Test Results" step (`dorny/test-reporter`) writes to the run's job summary, headed "N passed, N failed and N skipped", and the `test-reports` artifact before drawing a conclusion.

## How to use

Assuming you've cloned this repo and have Java 25 installed

1. Start Quarkus (`./gradlew quarkusDev`)
2. In another terminal, run `./curl_loop.sh`

Logs in (1) should be from `quarkus-virtual-thread`s, with no Quarkus errors, like so (one request, captured on Quarkus 4.0.2)

```text
2026-12-14 12:19:18,296 INFO  [com.beachape.auth.MyAuthMechanism] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Handling authentication in MyAuthMechanism
2026-12-14 12:19:18,298 INFO  [com.beachape.auth.MyAuthIdentityProvider] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Handling authentication in MyAuthIdentityProvider for user: joe-1
2026-12-14 12:19:18,298 INFO  [com.beachape.auth.MyAuthIdentityProvider] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Simulating IO by sleeping for 5 seconds
2026-12-14 12:19:23,305 INFO  [com.beachape.auth.MyAuthIdentityProvider] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Done sleeping, creating SecurityIdentity for user: joe-1
2026-12-14 12:19:23,317 INFO  [com.beachape.filters.ReqIdRequestFilter] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Processing request in ReqIdRequestFilter
2026-12-14 12:19:23,320 INFO  [com.beachape.routes.hello.GreetingResource] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Handling say-my-name within GreetingResource
2026-12-14 12:19:23,321 INFO  [com.beachape.routes.hello.GreetingResource] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Authenticated user: joe-1
2026-12-14 12:19:23,322 INFO  [com.beachape.filters.ReqIdResponseFilter] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Processing response in ReqIdResponseFilter
2026-12-14 12:19:23,322 INFO  [com.beachape.filters.ReqIdResponseFilter] (quarkus-virtual-thread-1) [Thread:quarkus-virtual-thread-1] Using existing request ID: bb011994-3bf9-49b3-bf32-7189a45e9fb3
```

--

# Standard Quarkus generated stuff

This project uses Quarkus, the Supersonic Subatomic Java Framework.

If you want to learn more about Quarkus, please visit its website: <https://quarkus.io/>.

## Running the application in dev mode

You can run your application in dev mode that enables live coding using:

```shell script
./gradlew quarkusDev
```

> **_NOTE:_**  Quarkus now ships with a Dev UI, which is available in dev mode only at <http://localhost:8080/q/dev/>.

## Packaging and running the application

The application can be packaged using:

```shell script
./gradlew build
```

It produces the `quarkus-run.jar` file in the `build/quarkus-app/` directory.
Be aware that it’s not an _über-jar_ as the dependencies are copied into the `build/quarkus-app/lib/` directory.

The application is now runnable using `java -jar build/quarkus-app/quarkus-run.jar`.

If you want to build an _über-jar_, execute the following command:

```shell script
./gradlew build -Dquarkus.package.jar.type=uber-jar
```

The application, packaged as an _über-jar_, is now runnable using `java -jar build/*-runner.jar`.

## Creating a native executable

You can create a native executable using:

```shell script
./gradlew build -Dquarkus.native.enabled=true
```

Or, if you don't have GraalVM installed, you can run the native executable build in a container using:

```shell script
./gradlew build -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true
```

You can then execute your native executable with: `./build/quarkus-vthread-pre-routes-1.0.0-SNAPSHOT-runner`

If you want to learn more about building native executables, please consult <https://quarkus.io/guides/gradle-tooling>.

## Related Guides

- REST ([guide](https://quarkus.io/guides/rest)): A Jakarta REST implementation utilizing build time processing and Vert.x. This extension is not compatible with the quarkus-resteasy extension, or any of the extensions that depend on it.

## Provided Code

### REST

Easily start your REST Web Services

[Related guide section...](https://quarkus.io/guides/getting-started-reactive#reactive-jax-rs-resources)
