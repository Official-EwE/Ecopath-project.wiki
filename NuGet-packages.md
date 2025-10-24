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

# Version Bumping
To bump a MINOR or MAJOR version, you can include the following commands in your commit message:

* `+semver: major` → increases MAJOR
* `+semver: minor` → increases MINOR
* `+semver: patch` → increases PATCH

If you only make backward-compatible changes, you only need to increase the PATCH version.
No command is needed in the commit message for that.
But if you want to bump the MINOR, include `+semver: minor` in your commit message.
(This can be placed anywhere in the message.)

Example:

<img width="308" height="208" alt="image" src="https://github.com/user-attachments/assets/1ce55405-30e4-4d4e-80d9-ac965686ef23" />



This would result in the next version being something like 1.4.0.
Note: You’ll need to update the consuming packages to:

`<PackageReference Include="Eii.ValueChain.Storage" Version="1.4.*-*"/>`


# Multi target packages
A package can target different frameworks, like `net48;net8.0`

<img width="384" height="502" alt="image" src="https://github.com/user-attachments/assets/d055cb3f-ea1f-436c-abf0-561b5dcc7305" />


# Transitive packages
When you add a package that references another package (which might in turn reference another package) you don't have to reference all packages. NuGet will figure out what other packages will be included: the "Transitive packages".

In this example the EwECore package has a reference to the EwEPlugin package, that in turn uses the EwEUtils package.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/688781d7-acfe-4613-a879-b3cd88810f02" />


# Add package sources
Nuget packages can come from many different places.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7251d4dd-866c-49f5-80c3-c85ff48f9092" />

Where packages come from
1. GitHub Packages (Official-EwE): all internal Eii.* packages are published to and restored from https://nuget.pkg.github.com/Official-EwE/index.json.
1. Buf Schema Registry (BSR): BSR.* generated SDKs come from https://buf.build/gen/nuget/index.json.
1. nuget.org: all other public dependencies.


This is enforced via packageSourceMapping in NuGet.config:
1. Eii.* → github-Official-EwE
1. BSR.* → BSR
1. Everything else → nuget.org

Example of a Nuget.config

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9d12beaf-208d-45a3-b6c4-d1c3757fc44f" />

## package source secrets
The GitHub and BSR package sources are protected with secrets.

The NuGet.config file in the solution describes what package sources to use. 
It does not hold the secrets! So this file can be added to the Git repo.

To install the (**PERSONAL**) passwords encrypted on Windows you can use the following CLI command:

`dotnet nuget add source "https://nuget.pkg.github.com/Official-EwE/index.json" -n "github-Official-EwE" -u "<your-github-username>" -p "<your-PAT>"`

This changes the mother of all NuGet.config files which is stored in `C:\Users\<user>\AppData\Roaming\NuGet`.
The secrets in this file are encrypted.






