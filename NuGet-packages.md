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

`<PackageReference Include="Your.Package.Name" Version="1.0.*"/>`

<img width="615" height="109" alt="image" src="https://github.com/user-attachments/assets/183648ab-de11-4f46-b992-ad9c98c0ff45" />

Here, `*` means the latest PATCH version will be used.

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

<img width="600" alt="image" src="https://github.com/user-attachments/assets/cd7d28aa-7b98-4b76-af22-d3a7ad3aa6da" />

## Getting BSR password
To access the BSR Package source you have to be able to log in to [BSR](https://buf.build/explore).
It's easiest to log in with your GitHub account:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b4bcd6d8-a62c-4cb4-bf4d-9bc3c915bf0e" />

Then go to the [Grpc SDK page](https://buf.build/surimi/surimi-protocol/sdks/main:grpc/csharp)

Enter a descriptive name and click Create:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3f63b0d0-7fe8-495d-854d-f380c6d34582" />

Copy the Username and the ClearPassword:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/618c7220-6ab9-4aad-b37b-0e629e9c8a36" />

You now can use that password to ad to your nuget.config:

## Adding package source secrets to your PC
The GitHub and BSR package sources are protected with secrets.

The NuGet.config file in the solution describes what package sources to use. 
It does not hold the secrets! So this file can be added to the Git repo.

To install the (**PERSONAL**) passwords encrypted on Windows, you must first remove them from `C:\Users\<user>\AppData\Roaming\NuGet`. Then you can use the following CLI command:
- github-Official-EwE: `dotnet nuget add source "https://nuget.pkg.github.com/Official-EwE/index.json" -n "github-Official-EwE" -u "<your-github-username>" -p "<your-PAT>"`
- BSR: `dotnet nuget add source "https://buf.build/gen/nuget/index.json" -n "BSR" -u "<your-github-username>" -p "<your-BSR-Password>"`

This changes the mother of all NuGet.config files which is stored in `C:\Users\<user>\AppData\Roaming\NuGet`.
The secrets in this file are encrypted.

**Note that GitHub Packages still requires a Personal Access Token (classic) with at least read:packages permissions. Fine-grained PATs are unsupported** 

**Note that a PAT can only be used on one computer; if you use multiple machines, each will need to have their own unique PAT installed**

## Troubleshooting

If Visual Studio displays a NuGet Package Source Authentication dialogue, enter your GitHub username and use your PAT as the password. If authentication fails, verify that your PAT has the required permissions



