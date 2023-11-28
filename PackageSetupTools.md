# R Package Setup Automation Tool

This tool is designed to streamline the process of setting up a new R package in RStudio, particularly for users who begin by creating a repository on GitHub. It includes a function, `setupNewPackageFromTemplate`, which automates the setup of a new package by copying contents from a predefined template and customizing them for the new package.

## Getting Started

### Prerequisites

- R and RStudio installed.
- A GitHub account and a new repository for your package.
- The `setupNewPackageFromTemplate` function available in your R environment.

### Initial Setup

1. **Create a New Repository on GitHub:**
   - Log into your GitHub account.
   - Create a new repository for your R package.

2. **Clone the Repository in RStudio:**
   - Open RStudio.
   - Go to `File` > `New Project` > `Version Control` > `Git`.
   - Enter the URL of your new GitHub repository and choose a local directory to clone the repo.

3. **Setup Package Structure Using `setupNewPackageFromTemplate`:**
   - In the R console, load the function `setupNewPackageFromTemplate`.
   - Run the function with the appropriate arguments to set up your package.

## Using `setupNewPackageFromTemplate`

The function `setupNewPackageFromTemplate` is used to copy the contents from a template directory to your new package directory. It also replaces placeholders in file names and file contents with your specific package name.

### Syntax

```R
setupNewPackageFromTemplate(package_name, packages_path, template)
```

### Parameters

- `package_name`: Name of your new package.
- `packages_path`: Path to your packages directory.
- `template`: Name of the template to use for package setup.

### Example

```R
setupNewPackageFromTemplate("MyNewPackage", "~/GitHub/Packages/", "PackageTools")
```

This example sets up a new package named "MyNewPackage" using the "PackageTools" template.
