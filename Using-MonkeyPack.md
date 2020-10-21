# Using MonkeyPack and mbget for ConnectIQ Development
## Introduction
Package managers are popular tools for sharing libraries and tools in many modern programming languages and environments. Examples include pip for Python, npm for the node.js and nuget for the .NET environment.

Through the use of Barrels, Connect IQ provides a mechanism to create libraries and import them into projects. However using barrels in a project using version control requires that the barrel binary is included in the repository, and there is no way to easily "release" a barrel for others to use.

## mbpkg
The python [mbpkg](https://pypi.org/project/mbpkg/) tool is a lightweight package manager for Connect IQ that uses GitHub releases to find and download barrel files for the library dependencies in a project.

The tool follows the principle of convention over configuration. If the project is configured appropriately downloading and preparing the dependencies is as simple as calling: `$ mbget update` on the command line in the project.

mbget uses a map of Dependencies to Github repository paths, to search for a release that matches the version declared in the project manifest file.

### Installing

Installing mbpkg requires Python 3.6 or greater to be installed, Python installers can be found on the python.org [web page](https://www.python.org/downloads)

Once python is installed, use `pip` to install the latest version of mbpkg using the command `$ pip3 install mbpkg`

### GitHub Interaction
mbget can access any open source repository on GitHub with no additional parameters required, but there are some conditions where a github API token must be provided to the tool. Github API tokens can be generated [here](https://github.com/settings/tokens/new).

1. When a barrel dependency is not in a public repository, an API key with the `repo` OAuth scope must be provided to the tool.
2. The GitHub API rate limits unauthenticated requests to __60 requests/hour__, depending on the number of dependencies, and the number of other GitHub enabled tools that are being used, it is not uncommon to hit this limit. With a token the limit of jumps to __5000 requests/hour__

The token can be passed into the tool using either the command line or through an environment variable.

#### Command Line
`$ mbget --token [API TOKEN] update`

#### Environment
```
export MBGET_GH_TOKEN=<API_TOKEN>
mbget update
```

## Configuring the Project

mbget requires only 1 additional file to be added to the project root. A packages.txt file that tells mbget where to find the barrels. The format of the file is simple. If your project relies on `LibraryA` which can be retrieved from the Github project `github_user/LibraryA` and `LibraryB` which can be retrieved from the project `github_user/LibraryB` the packages.txt file would contain:

```
LibraryA=>github_user/LibraryA
LibraryB=>github_user/LibraryB
```

## Configuring the barrel repository

If you would like your barrel repository to be compatible with mbget, there are some requirements that need to be fulfilled.

mbget uses GitHub releases to discover the versions of a barrel that are available.

1. When creating git tags in the barrel repository use [semantic versioning](https://semver.org/).
1. Include the *.barrel file for the version as an asset on the release.
  - The name of the barrel is not important, but it must have the `.barrel` extension

For an example of a barrel project that is configured for mbget take a look at the [gcaufield/MonkeyInject](https://github.com/gcaufield/MonkeyInject) or [gcaufield/MonkeyTest]((https://github.com/gcaufield/MonkeyTest) repositories

## Using mbget

Once the project is configured, mbget can be run using `$ mbget update` the tool will then read the manifest.xml and the packages.txt files and attempt to find and download the required barrels.

By default the tool will put the downloaded barrels into a `.mbpkg/` folder, it is recommended that this folder is ignored in your SCM.

mbget will also rewrite the project's barrels.jungle file, to point at the barrels that it has downloaded.

**Currently mbget will blow away the barrels.jungle file when it adds to it. Which means it cannot co-exist with barrels that it does not manage. There are ways to work around this by adding non-managed barrels into a different jungle file, or by changing the output directory that is passed to mbget**

## Advanced usage

If the project is setup in the conventional way, usage is straight forward, but the tool does allow for the default files, and directories to be over written using either the command line or a mbgetcfg.ini

### Command line arguments

```
usage: mbget [-h] [-t TOKEN] [-m MANIFEST] [-p PACKAGE] [-j JUNGLE] [-o DIRECTORY] {update} ...

Connect IQ Package Manager

positional arguments:
  {update}
    update              Download and update dependencies

optional arguments:
  -h, --help            show this help message and exit
  -t TOKEN, --token TOKEN
                        Github API token for requests
  -m MANIFEST, --manifest MANIFEST
                        Specify application manifest
  -p PACKAGE, --package PACKAGE
                        Specify the package map text file
  -j JUNGLE, --jungle JUNGLE
                        Barrel Jungle file
  -o DIRECTORY, --directory DIRECTORY
                        Specify directory to store barrels in
```

### mbgetcfg.ini

All of the optional command line arguments (except for the __token__) can be passed into the tool by adding an mbgetcfg.ini file into the root of the ConnectIQ project. The config entries match with the long names of the arguments.

```
[mbget]
package = packages.txt
manifest = manifest.xml
jungle = barrels.jungle
directory = .mbpkg
```