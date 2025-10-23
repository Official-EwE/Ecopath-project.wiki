EII uses NuGet packages to share libraries. You can add a version to a library so people can develop within a stable context.

# SemVer
Semantic Versioning (SemVer) is used for package versions:
MAJOR.MINOR.PATCH

MAJOR version: when you make incompatible API changes
MINOR version: when you add functionality in a backward-compatible way
PATCH version: when you make backward-compatible bug fixes

(See also [semver.org](ook https://semver.org/), [GitVersion docs](https://gitversion.net/docs/learn/intro-to-semver), or [Microsoft NuGet docs](https://learn.microsoft.com/en-us/nuget/concepts/package-versioning)

So when you fix a bug or implement something without changing the interface, you only need to increase the PATCH version.
This is basically the case for every PR that gets merged, except when the interface changes. In that case, the MINOR or even the MAJOR version should be increased.
More about package dependency resolution at [learn.microsoft.com/en-us/nuget/concepts/dependency-resolution](https://learn.microsoft.com/en-us/nuget/concepts/dependency-resolution)


# Wildcards

To avoid having to update the consuming packages with a new package reference (e.g., from 1.0.4 to 1.0.5), you can use a wildcard.
Example:

`<PackageReference Include="Your.Package.Name" Version="1.0.*-*"/>`

<img width="502" height="107" alt="image" src="https://github.com/user-attachments/assets/2e8ee606-6091-4ae9-9b96-3af7960a79b9" />

Here, `*-*` means the latest PATCH version and any prerelease tags will be used.
Examples of prerelease tags:

1.0.32-2
1.0.0-alpha

We probably don’t need to use prerelease tags for now.
When the MINOR or MAJOR version changes, the PATCH (and MINOR in case of a higher MAJOR) resets to 0.
(Gaps in version numbers are allowed.)

An example:
<img width="189" height="416" alt="image" src="https://github.com/user-attachments/assets/ff6b71bb-e37d-4a55-8552-5280a28cb654" />


# GitHub Actions
Building, packaging, and pushing packages can be automated using GitHub Actions.
I’ve created two actions that can be called from any project:
📍 Eii.GithubActions Repository


ReleaseNuGetPackageNet48Net80
Uses windows-latest to create multi-target .NET Framework 4.8 / .NET 8.0 packages.


ReleaseNuGetPackageNet80
Uses ubuntu-latest and can only build .NET 8.0 binaries.


Example of a multi-target package: