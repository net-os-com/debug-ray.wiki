# Releasing

`.github/workflows/release.yml` builds on macOS, signs and notarises when the
secrets are present, and attaches the DMG and zip to a GitHub release.

```bash
npm version minor        # tags v0.2.0
git push --follow-tags   # the tag triggers the release
```

The workflow creates the draft release itself before building. electron-builder
publishes the zip and the dmg through two publishers that run at the same time,
and with no release to attach to both create one — which is how v0.2.0 and
v0.3.0 ended up split across two drafts for the same tag. Creating it up front
leaves them nothing to race over, and the release is only marked published once
every asset is attached.

Running the workflow by hand (`workflow_dispatch`) builds the same artefacts but
uploads them to the run instead of publishing a release — useful for testing the
pipeline.

Locally, `npm run dist` builds unsigned into `dist/` (it sets
`CSC_IDENTITY_AUTO_DISCOVERY=false`). `dist/` is gitignored.

## Updates

The app checks GitHub for a newer release on startup and from **Check for
Updates…** in the application menu. Nothing downloads on its own: a release is
well over a hundred megabytes, so the banner says an update exists and waits to
be asked.

The startup check is silent and says nothing when it finds nothing; the menu
item answers either way, or it would look broken. macOS only installs updates
that are signed and notarised, so checking is skipped entirely in an unpackaged
build.

## Signing

Until the secrets below exist the workflow still runs, but it warns and produces
an unsigned build. Signing needs a **Developer ID Application** certificate —
not the Apple Development or Apple Distribution certificates, which are for
devices and the App Store.

1. In the Apple Developer portal, under Certificates, create a
   **Developer ID Application** certificate and install it. Creating one
   generally requires the Account Holder role.
2. In Keychain Access, export it including its private key as a `.p12`.
3. Create an app-specific password at appleid.apple.com for notarisation.
4. Add the secrets (each command prompts for the value, except the team id):

```bash
base64 -i developer-id.p12 | gh secret set MACOS_CERTIFICATE --repo net-os-com/debug-ray
gh secret set MACOS_CERTIFICATE_PASSWORD --repo net-os-com/debug-ray
gh secret set KEYCHAIN_PASSWORD --repo net-os-com/debug-ray
gh secret set APPLE_ID --repo net-os-com/debug-ray
gh secret set APPLE_APP_SPECIFIC_PASSWORD --repo net-os-com/debug-ray
gh secret set APPLE_TEAM_ID --repo net-os-com/debug-ray --body P8D7SFY2ZW
```

`KEYCHAIN_PASSWORD` is only used for the throwaway keychain on the runner, so
any random string will do. The workflow prints the identities it found and runs
`codesign --verify` plus `spctl --assess` afterwards, so a misconfigured
certificate fails the build rather than shipping something broken.

`build/entitlements.mac.plist` carries the three exemptions Electron needs under
the hardened runtime, which notarisation requires.

## Packaging trap

electron-vite's `externalizeDepsPlugin()` leaves everything in `dependencies`
unbundled, so `node_modules/**` has to stay in electron-builder's `files`.
Without it the packaged app starts and immediately fails on a missing import —
and only in a release build, never in dev. electron-builder prunes
devDependencies from that itself.

## Opening a downloaded build

A signed and notarised build opens normally. An unsigned one is quarantined by
macOS and reports itself as damaged; after dragging it to Applications:

```bash
xattr -dr com.apple.quarantine "/Applications/NetOS Debug.app"
```
