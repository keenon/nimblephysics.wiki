We recommend VSCode for developers of DiffDART, and developing inside a Docker container. You're free to use other tools, but then you're on your own to get all your dependencies set up.

First off, you need to ensure you have two pieces of software installed:
* [VSCode](https://code.visualstudio.com/) - An amazing, free, and open source IDE by Microsoft
* [Docker](https://www.docker.com/) - A lightweight alternative to VMs (ish)

Once you've downloaded VSCode and Docker, you'll need to open up VSCode and install the "Remote - Containers" extension for VSCode. You can read more [here](https://code.visualstudio.com/docs/remote/containers-tutorial) if you're interested, though it shouldn't be necessary.

Once that's installed, if you're on a Mac you'll need to start the Docker Mac app, in order to host the linux VM that will run your Docker instances.

Now open up the `diffdart` folder in VSCode. You may see a notification in the bottom right that says "Folder contains a Dev Container configuration file. Reopen folder to develop in a container ([learn more](https://aka.ms/vscode-remote/docker))." If you do, you can simply click the "Reopen in container" button. If you don't see that, you manually boot into the container with the following:
* Hit `shift`+`ctrl`+`p` to open a command window in VSCode
* You're looking for "Remote Containers - Open in containing folder" so type as much as you need in order to get that to come up, and then click on it (or press enter)
* This will open a folder dialog to pick which folder to open in the container. Just select the root of the `diffdart` repo.

It make take a second while VSCode downloads, builds, and boots your Docker container locally. Once it's done, VSCode will automatically connect you into the Docker host and the screen will refresh and you'll have a self-contained development environment running in CentOS 7, with all the dependencies and tools pre-installed for you. Why CentOS 7? Because that's what PyPI requires we build our deployed code in in order to be compatible with as many linux distros as possible when people `pip install diffdart`. Since that's what our CI system uses, that's the development environment too to avoid confusion and pain.