# Closed-Source Software Release Workflow

English | [中文](release-workflow.md)

This repository is used to publish documentation and binary packages for multiple closed-source software products. Source code should stay in private repositories. This public release repository should only contain documentation and GitHub Release assets.

## Repository Structure

```text
README.md
README.en-US.md
products/
  product-slug/
    README.md
    README.en-US.md
docs/
  release-workflow.md
  release-workflow.en-US.md
SECURITY.md
SECURITY.en-US.md
```

Each product should use its own `product-slug`, for example:

- `diadia-phone-pc-transfer`
- `another-product`

## Release Naming

When multiple products share one release repository, tags must include the product name to avoid version conflicts:

```text
diadia-phone-pc-transfer-v2026.06.17.14
another-product-v2026.07.01.1
```

Recommended release title:

```text
diadia Phone PC Transfer v2026.06.17.14
```

## Asset Naming

Windows x64 package:

```text
ProductName-win-x64.zip
SHA256SUMS.txt
```

If a product later ships macOS, Linux, Android, or iOS builds, keep using platform suffixes:

```text
ProductName-macos-arm64.dmg
ProductName-linux-x64.AppImage
ProductName-android.apk
```

## Release Process

1. Build and test the product in the private source repository.
2. Generate the user-facing zip package or installer.
3. Generate `SHA256SUMS.txt`.
4. Create a product-specific tag in this release repository.
5. Upload release assets.
6. Update the product README with the current version, known issues, and download links.

## Stability Requirements

Before release, verify at least:

- The app starts.
- Core user workflows pass end to end.
- The package contains no source files, symbol files, temporary files, or debug logs.
- Windows packages should not contain `.pdb` files unless the release is explicitly a debug build.
- GitHub Release `Source code.zip` should only contain this release repository's documentation.

## Closed-Source Notes

Closed-source distribution can raise the barrier for casual source copying, but it cannot make software impossible to reverse engineer. Stronger protection, such as commercial obfuscation, Native AOT, code signing, and license checks, should be designed and verified separately in the private source repository.

