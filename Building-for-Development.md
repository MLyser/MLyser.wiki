How to build the app from source for and development. Jump ahead to one of the next sections to learn how to build with Premake.

## Using the Git Code Repository

If you are planning to make changes or contribute to Premake, working directly against the source code repository is the way to go. The repository contains various [submodules](https://github.com/MLyser/MLyser/wiki/Dependencies) and other  [third party dependencies](https://github.com/MLyser/MLyser/wiki/Dependencies) that it depends on. Instruction for getting the third party dependencies will be explained later in this section.

First clone the repository and is submodules recursively 

```
git clone --recurse-submodules https://github.com/MLyser/MLyser.git
```

If you accidentally forgotten to clone the submodules you can use ` git submodule update --init --recursive
 ` to update the submodules after cloning the repo.

Next use the [scripts](https://github.com/MLyser/MLyser/tree/master/scripts) provided in the repo to generate the project files and you should be good to go for development. The [premake file](https://github.com/MLyser/MLyser/blob/master/premake5.lua) is very simple and can be build for a myriad of systems. 

## Getting the Third Party Dependencies 
The project uses [Pytorch](https://pytorch.org/) and [QT](https://www.qt.io/download-open-source?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5) distributed binaries. Please go to their respective website on instructions how to obtain the binaries. 

After getting them move them to the [Mlyser's vendor](https://github.com/MLyser/MLyser/tree/master/MLyser/vendor) folder and the build system will take care of the rest.
(Note : Not the global vendor folder)