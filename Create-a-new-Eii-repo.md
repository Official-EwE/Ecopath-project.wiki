To create a new Eii repo you can use a repo template.

# Windows or Linux
First, decide if the package has to run on Linux only, or has to be compiled for Windows and Linux

* The `TemplateRepoWindowsEii` is a template that produces a Nuget package for .net48 and .net10.0.
* The `TemplateRepoUbuntuEii` is a template that produces a Nuget package for .net10.0.


# create the repo
You probably want to add a "Eii" prefix to the name.

**And select the correct template!!**
<img width="726" height="871" alt="image" src="https://github.com/user-attachments/assets/f1f05d4b-50bd-4c03-bbd2-6482c782f987" />


# Then clone the created repo
Copy the web URL
<img width="788" height="553" alt="image" src="https://github.com/user-attachments/assets/76b0e501-0812-4356-9f0f-6841675d9537" />


Start Visual Studio 2026 and select "Clone a repository"

<img width="667" height="400" alt="image" src="https://github.com/user-attachments/assets/1db1a565-2af9-4e6e-8fea-7c1784ed907f" />

# Rename every TemplateRepoWindowsEii 

After the solution is cloned, close the Visual Studio.

Rename every instance of "TemplateRepoWindowsEii" to the name of your repo. In this case "Eii.TestWindowsRepo".

* Rename the TemplateRepoWindowsEii.slnx file
* Rename the TemplateRepoWindowsEii subdirectory
* Open the TestWindowsRepo.slnx file in a text editor and replace every "TemplateRepoWindowsEii" with "Eii.TestWindowsRepo"
* Rename the TestWindowsRepo/TemplateRepoWindowsEii.csproj file
* Open the TestWindowsRepo.csproj file in a text editor and replace every "TemplateRepoWindowsEii" with "Eii.TestWindowsRepo"
* Remove or rename the class.cs file




