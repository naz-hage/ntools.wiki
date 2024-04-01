# Welcome to the NTools Wiki

## Overview

This wiki provides detailed information about the NTools, a collection of software tools designed to automate various build and test tasks on Windows clients. These tools are designed to simplify your workflow and enhance productivity, whether you're a developer working on a local machine or using GitHub Actions for continuous integration.

## Tools

### Nbackup

[Nbackup](./Nbackup/README.md) is a tool that uses `robocopy` to backup a list of files and folders from a source to a destination. It is designed to be reliable and efficient, ensuring that your data is safe.

Nbackup command line options:

```cmd
 Nbackup.exe [-i value] [-n value] [-performbackup value]

      - `i`       : input backup file which specifies source, destination and backup options. See [backup.json](./nBackup/Data/backup.json) for a sample input backup json file. (string, default=)
      - `v`       : Verbose Values: true | false.  Default is false (true or false, default=False)
      - `performbackup` : Values: true | false.  false displays options and does not perform backup (default=True)
```

### Nbuild (Nb)

[Nbuild](./Nbuild/README.md) is a tool that launches MSBuild with a target to build. It simplifies the build process and makes it easier to manage your projects.

### Ngit (Ng)

[Ngit](./Ngit/README.md) is a simple wrapper for the `Git` tool that performs simple commands such as get tag and set tag.

### NbuildTasks

[NbuildTasks](./NbuildTasks/README.md) is a class library that exposes `MSBuild` tasks. It is used by `Nbuild` to perform various tasks such as web download and tools installation during the build of any project.

## Installation

To get started with the NTools, follow these steps:

1. Clone this repository to your local machine.
2. Open a command prompt in administrative mode and navigate to the root folder of the repository.
3. Change the PowerShell execution policy to allow the installation script to run. Run the following command:

    ```cmd
    Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process
    ```

4. Run the following command to install the tools:

    ```cmd
    install.bat
    ```

This command will install the Dotnet Core Desktop runtime and download the Ntools from GitHub. The tools will be installed in the `C:\Program Files\Nbuild` folder.

## Usage

Once installation is complete, you can use the NTools from the command line. Open a Terminal and navigate to your solution folder. Here are some examples:

- Build a solution:

    ```cmd
    nb.exe solution
    ```

- Clean a solution:

    ```cmd
    nb.exe clean
    ```

- Run tests on a solution:

    ```cmd
    nb.exe test
    ```

- Create a staging build:

    ```cmd
    nb.exe staging
    ```

- Display available options:

    ```cmd
    nb.exe -cmd targets
    ```

## Feedback

Don't hesitate to write an [issue](https://github.com/naz-hage/ntools/issues) if you have any questions or suggestions. We appreciate your feedback and are constantly working to improve NTools.

## Additional Resources

- [#file:README.md](#file:README.md-context)