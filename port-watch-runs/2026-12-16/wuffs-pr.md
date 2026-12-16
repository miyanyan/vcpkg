Adds [Wuffs v0.3.6](https://github.com/google/wuffs/tree/v0.3.6), the stable single-file C distribution. Consumers define `WUFFS_IMPLEMENTATION` in one translation unit. This packages the upstream generated file without rebuilding it or shipping the language toolchain. The [v0.3.6 license](https://github.com/google/wuffs/blob/v0.3.6/LICENSE) is Apache-2.0.

The name matches the [upstream project](https://github.com/google/wuffs) and its public API prefix. I could not verify the Repology listing from the build environment, so I left the name evidence boxes unchecked.

### Validation

Debian 13 x86_64, GCC 14.2.0, `x64-linux`. Installed with `./vcpkg install wuffs:x64-linux`. Compiled the installed implementation and a separate C99 consumer, linked and ran both with `-O0 -g` and `-O2 -DNDEBUG`. Both produced CRC-32 `cbf43926` for `123456789`. Ran format-manifest, x-add-version --all and git diff --check. Verified the version entry against the committed port tree.

- [x] Changes comply with the [maintainer guide](https://github.com/microsoft/vcpkg-docs/blob/main/vcpkg/contributing/maintainer-guide.md).
- [x] The packaged project is [mature and ready for broad sharing with vcpkg users](https://learn.microsoft.com/vcpkg/contributing/maintainer-guide#packaged-projects-should-be-mature)
    - [x] Has a release at least 6 months old or 6 months of demonstrated public development
    - [ ] Is an official component of something else meeting that criteria
    - [ ] Some other reason (please explain)
- [ ] The packaged project shows strong association with the chosen port name. Check this box if at least one of the following criteria is met:
    - [ ] The project is in Repology: https://repology.org/project/wuffs/versions
    - [ ] The project is amongst the first web search results for "wuffs" or "wuffs C++". Include a screenshot of the search engine results in the PR.
    - [ ] The port name follows the 'GitHubOrg-GitHubRepo' form or equivalent `Owner-Project` form.
- [x] Optional dependencies of the build are all controlled by the port. A dependency is controlled if it is declared an unconditional dependency in `vcpkg.json`, or explicitly disabled through patches or build system arguments such as [CMAKE_DISABLE_FIND_PACKAGE_Xxx](https://cmake.org/cmake/help/latest/variable/CMAKE_DISABLE_FIND_PACKAGE_PackageName.html) or [VCPKG_LOCK_FIND_PACKAGE](https://learn.microsoft.com/vcpkg/users/buildsystems/cmake-integration#vcpkg_lock_find_package_pkg)
- [x] The versioning scheme in `vcpkg.json` matches what upstream says.
- [x] The license declaration in `vcpkg.json` matches what upstream says.
- [x] The installed as the "copyright" file matches what upstream says.
- [x] The source code of the component installed comes from an authoritative source.
- [x] The generated "usage text" is brief and accurate. See [adding-usage](https://github.com/microsoft/vcpkg-docs/blob/main/vcpkg/examples/adding-usage.md) for context. Don't add a usage file if the automatically generated usage is correct.
- [x] The version database is fixed by rerunning `./vcpkg x-add-version --all` and committing the result.
- [x] Exactly one version is added in each modified versions file.

