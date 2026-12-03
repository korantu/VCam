# VCam

VCam is an open-source iOS tweak for jailbroken devices. It uses a locally stored video as a virtual camera source. The floating camera button opens the video picker and shows whether the virtual camera is active. The button can be dragged and snaps to the nearest screen edge.

## Scope and compatibility

- The tweak targets iOS 14.0 and later on arm64 and arm64e. These are build targets. Device and jailbreak compatibility have not been verified here.
- The implementation substitutes video sample buffers. The photo and preview hooks pass through to AVFoundation, and the capture callback does not use the media reader's audio output. The original README's claim of full video, audio, and photo replacement overstates the implementation.
- The separate Settings pane has source files in this repository, but the top-level Makefile excludes it from the package build.
- Video is read locally. The project does not require an activation code or upload the device identifier.

## Repository and CI

| Path | Purpose |
| --- | --- |
| `Tweak.xm` | Floating controls, media picker, and camera integration |
| `MediaManager.m` | Reading and looping local video |
| `vcamsettings/` | Source for the separate Settings pane |
| `setup.sh` | Helper for publishing a new copy of the repository to GitHub |
| `.github/workflows/build.yml` | GitHub Actions workflow that packages the tweak |

The CI runner is a GitHub-hosted macOS machine. The workflow builds with Theos, the iOS SDK, and Logos, then reports two artifacts on the workflow run page.

- **VCam-deb** contains the Debian package, which bundles the compiled tweak and package metadata.
- **VCam-dylib** contains the standalone compiled dynamic library.

The workflow defines these two artifact names. There is no `VCam-full` upload in the current workflow. The repository's setup helper is separate from the CI runner and is for publishing a new copy, so it is unnecessary for an existing clone.

## License

MIT
