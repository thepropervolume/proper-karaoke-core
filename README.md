# Proper Karaoke Core

Karaoke Core is the shared TypeScript package for The Proper Volume Karaoke Booth and Studio. Its first version defines lyric cue and word timing in seconds and supports plain LRC, Enhanced LRC and SRT interchange.

Run `npm ci` and `npm pack` from a Core checkout to build the npm tarball. Published tarballs and checksums are also available from [GitHub Releases](https://github.com/thepropervolume/proper-karaoke-core/releases). The package works in a browser renderer or under Node 22 and newer.

    npm install --save-exact ./vendor/thepropervolume-karaoke-core-0.1.5.tgz

Import the shared API from the package root:

~~~ts
import { parseLrc, toSrt, type LyricLine } from '@thepropervolume/karaoke-core';

const { lines } = parseLrc('[ti:Example]\n[00:05.00]Time to sing');
const cues: LyricLine[] = lines;
const subtitles = toSrt(cues);
~~~

Both parsers accept an optional makeId callback. LRC retains timed words and uses a closing timestamp when present. SRT provides line timing. Studio project JSON and TPV kit formats belong in Studio. Catalog providers, authentication, IPC and the app interfaces belong in their respective repositories.

## Desktop updates

Import `@thepropervolume/karaoke-core/desktop-updates` from the Electron main process. The CommonJS export can also be used from ESM. Pass `product` (`booth` or `studio`), the installed release's numeric `runningVersion`, and a private application `cacheDirectory` to `createDesktopUpdater`. The published Ed25519 public key is built in. Tests can pass their own `publicKey` and `fetch`.

The updater reads the fixed product, operating-system and architecture feed at `https://release.thepropervolume.com`. It verifies the manifest signature before selecting a newer compatible release, then streams any requested package to the private cache and verifies its length and SHA-256. Package URLs are constructed from signed version and filename fields. Keep the exact returned update object in the main process and pass only its display data to the renderer.

`notify` checks for updates and returns a release for review. `download` and `install` both stage a verified package. `off` skips automatic checks while allowing an explicit `check({ manual: true })`. `download(update)` can stage a release on request. `prepareInstall(update)` rechecks the cached bytes just before the app hands the package to the OS. The caller controls prompts and when an install can begin. On Linux, `applyAppImageUpdate(update, currentAppImage)` replaces the exact running AppImage with a verified sibling file without restarting the app.

Bundled CLIs can call `runDesktopUpgrade(updater, hooks)` for an explicit upgrade. Use a dedicated `notify` updater for the recognized desktop and its package kind. Supply `ensureClosed` to enforce the application's own running-process and work-in-progress checks. Core calls it before requesting the feed and again before handing off the verified installer. The `launchInstaller` hook applies or opens the package using the application's platform adapters. For AppImage installs, supply the exact running image path instead. Core applies the verified sibling replacement and never starts the desktop. Optional checking and downloading hooks can drive CLI progress output.

## Shell completion

Use `@thepropervolume/karaoke-core/shell-completion` from the CLI. Call `resolveCompletionShell(shell)` with an explicit shell or no argument to detect the invoking shell. `renderShellCompletion(shell, { commandName, aliases })` returns a Bash, Zsh, fish, or PowerShell script suitable for standard output. For a separate, explicit install command, call `installShellCompletion` with the same arguments. It updates a managed completion block in the current user's startup files and reports their paths. Re-running it with the same settings leaves those files unchanged.

The adapters ask their own CLI for offline candidates with `__complete <prior words> @cursor=<partial word>`. Output one candidate per line, or return `@file` or `@directory` to use shell-native path completion. Append `=<option>=` to the directive for values written as `--option=value`. The command grammar and candidate selection stay in the application.

Generated scripts export their shell and fingerprint when loaded. On an explicit help request, `loadedShellCompletion(command, env)` lets the CLI suggest reloading an older script. It launches no process and reads no profile. A CLI with its own standard install paths can pass their bounded, decoded file contents to `shellCompletionScriptState` to identify a previous recognizable generated script before it is loaded. This includes a single managed completion block surrounded by other profile settings. A Bash startup file containing only the loader reports an unknown state. Existing application command changes are completed through the running CLI's offline candidate protocol. An older export with no fingerprint in an unknown location cannot be identified from the CLI.

## Building and releasing

Run npm ci and npm test. npm pack builds the distributable with runtime files, TypeScript declarations, corresponding source, and license notices. Release by tagging a commit on main with the package version, such as v0.1.1. The workflow runs the tests and creates a GitHub release with the npm tarball and its SHA-256 checksum.

## Installing in Booth or Studio

Download the versioned asset from the GitHub release and verify it against SHA256SUMS.txt. On Windows use Get-FileHash -Algorithm SHA256. On Linux or macOS use sha256sum or shasum -a 256.

Put the verified tarball and checksum under vendor/ in the consuming repository. Run the pinned install shown above, then commit the tarball, package.json and package-lock.json with that app's integration changes. This lets npm ci resolve the same package from a clean checkout without registry credentials. Repeat the verification for every version upgrade.

The first integration should replace Studio's duplicate LRC and SRT adapters and timeline types. Migrate Booth's matching timing types after its parser and renderer accept the same fields. Keep app-specific format wrappers available during the migration.

## License

Karaoke Core source is available under the [Mozilla Public License 2.0](LICENSE). See [licensing and branding](LICENSING.md) for the covered source and earlier versions.
