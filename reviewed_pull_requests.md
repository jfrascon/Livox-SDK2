# Reviewed pull requests

Upstream Livox-SDK2 pull requests reviewed for this fork as of 2026-12-14. A PR that does not appear here has not been reviewed in this pass.

| Status | Meaning |
| --- | --- |
| `merged` | Integrated into `main`. |
| `skipped` | Reviewed and deliberately left out of the fork. |
| `revisit` | Reviewed, with a specific reason to take another look later. |

- [#31](https://github.com/Livox-SDK/Livox-SDK2/pull/31) (**skipped**): Changes Git attributes. Closed upstream and unrelated to the SDK behavior needed by this fork.
- [#34](https://github.com/Livox-SDK/Livox-SDK2/pull/34) (**skipped**): Changes the scope of one-byte structure packing. Closed upstream and would need ABI and packet-layout checks before adoption.
- [#35](https://github.com/Livox-SDK/Livox-SDK2/pull/35) (**skipped**): Adds Debian packaging and a build script. The existing SDK installation is sufficient for the driver.
- [#38](https://github.com/Livox-SDK/Livox-SDK2/pull/38) (**revisit**): Addresses detection on a second initialization, reported on Windows. Revisit if repeated initialization on Windows becomes a requirement.
- [#43](https://github.com/Livox-SDK/Livox-SDK2/pull/43) (**skipped**): Changes compilation flags for Arch Linux and adds an include that is already in upstream. The current Linux build works without those toolchain changes.
- [#53](https://github.com/Livox-SDK/Livox-SDK2/pull/53) (**revisit**): Fixes an uninitialized SDK configuration pointer in the host-IP initialization path. Revisit commit `5f29f67` if an application needs `LivoxLidarSdkInit` without a JSON file.
- [#57](https://github.com/Livox-SDK/Livox-SDK2/pull/57) (**skipped**): Packages the SDK as a ROS 2 package. The driver already works with the SDK installed as an external library.
- [#63](https://github.com/Livox-SDK/Livox-SDK2/pull/63) (**skipped**): Combines a CMake update with a broader set of source and toolchain changes. Its first commit, `f2ff876`, was the reference for #142, which keeps the stock Ubuntu 18.04 CMake usable and covers all eleven files.
- [#83](https://github.com/Livox-SDK/Livox-SDK2/pull/83) (**skipped**): Addresses missing integer-type includes under GCC 13. Upstream `68ae1e1` already adds the necessary includes.
- [#85](https://github.com/Livox-SDK/Livox-SDK2/pull/85) (**skipped**): Adds missing integer-type includes for Ubuntu 24.04. Upstream `68ae1e1` already contains both includes.
- [#91](https://github.com/Livox-SDK/Livox-SDK2/pull/91) (**skipped**): Adds the same includes as #85. Upstream already covers the build fix.
- [#93](https://github.com/Livox-SDK/Livox-SDK2/pull/93) (**skipped**): Mixes macOS build fixes with a Unix socket change that forces wildcard binding. #140 is the narrower option if macOS support is needed.
- [#98](https://github.com/Livox-SDK/Livox-SDK2/pull/98) (**skipped**): Commit `14b0069` exports CMake targets for installed SDK libraries. An external CMake consumer linked successfully against both targets in a local test, but `livox_ros_driver2` already finds the SDK with its current build.
- [#99](https://github.com/Livox-SDK/Livox-SDK2/pull/99) (**skipped**): Revises fixed-width integer types and includes for GCC 13. The current upstream SDK already builds on Ubuntu 24.04.
- [#100](https://github.com/Livox-SDK/Livox-SDK2/pull/100) (**skipped**): Bundles a CMake 3.6 minimum with the GCC include fix. Upstream already covers the includes, and #142 updates the CMake minimum across all current files.
- [#108](https://github.com/Livox-SDK/Livox-SDK2/pull/108) (**skipped**): Adds three C++ integer-type includes. Two are already upstream and merging the PR duplicates one of them. The third is unnecessary for the tested Ubuntu 24.04 build, and the patch leaves the `fmt` warning about `char8_t` in place.
- [#109](https://github.com/Livox-SDK/Livox-SDK2/pull/109) (**skipped**): Changes AppleClang warning flags. #140 also addresses Mid-360 discovery on macOS, so it is the better candidate if that platform is needed.
- [#111](https://github.com/Livox-SDK/Livox-SDK2/pull/111) (**skipped**): Addresses the same Ubuntu 24.04 include problem already fixed upstream.
- [#119](https://github.com/Livox-SDK/Livox-SDK2/pull/119) (**skipped**): Raises the minimum to CMake 3.10 and refactors the build configuration. #142 covers the minimum-version change for all current entry points.
- [#121](https://github.com/Livox-SDK/Livox-SDK2/pull/121) (**skipped**): Raises the CMake floor to 3.24 and adds GCC includes already present upstream. #142 keeps Ubuntu 18.04 usable with its stock CMake.
- [#126](https://github.com/Livox-SDK/Livox-SDK2/pull/126) (**skipped**): Bundles Ubuntu 24.04 build changes with formatting and quick-start example edits. The upstream SDK already builds on Ubuntu 24.04.
- [#128](https://github.com/Livox-SDK/Livox-SDK2/pull/128) (**skipped**): Moves older entry points to CMake 3.10 for CMake 4 compatibility. #142 also covers the two samples added since those changes were prepared.
- [#129](https://github.com/Livox-SDK/Livox-SDK2/pull/129) (**skipped**): Proposes Mid-70 support. This fork is currently used with a Mid-360.
- [#130](https://github.com/Livox-SDK/Livox-SDK2/pull/130) (**skipped**): Another proposal for Mid-70 support. There is no Mid-70 deployment to validate it against.
- [#131](https://github.com/Livox-SDK/Livox-SDK2/pull/131) (**skipped**): Forces a GCC include from CMake. The headers that needed it already include it on upstream `master`.
- [#132](https://github.com/Livox-SDK/Livox-SDK2/pull/132) (**skipped**): Packages the SDK for `colcon` and `ament_cmake`. The current standalone SDK installation works with the driver.
- [#133](https://github.com/Livox-SDK/Livox-SDK2/pull/133) (**skipped**): Tries to return early when a JSON file cannot be opened, but the added statement lacks a semicolon. #134 is the working version already in `main`.
- [#134](https://github.com/Livox-SDK/Livox-SDK2/pull/134) (**merged**): Returns an error when the SDK cannot open its JSON configuration. Verified that the public initialization call returns false instead of aborting.
- [#139](https://github.com/Livox-SDK/Livox-SDK2/pull/139) (**merged**): Releases SDK resources after failed initialization. In a localhost test with an occupied UDP port, three retries left no extra file descriptors or threads.
- [#140](https://github.com/Livox-SDK/Livox-SDK2/pull/140) (**revisit**): Addresses AppleClang compilation and Mid-360 broadcast binding in two focused commits. The author tested on macOS with a physical sensor. Revisit if the fork needs macOS support.

## CMake minimum contribution

[PR #142](https://github.com/Livox-SDK/Livox-SDK2/pull/142) is included in `develop`. It sets CMake 3.10 as the minimum in all eleven `CMakeLists.txt` files, including the two samples missing from #63. This keeps the stock CMake 3.10.2 on Ubuntu 18.04 usable.
