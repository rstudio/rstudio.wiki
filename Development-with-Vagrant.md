> ### ⚠️ Warning ⚠️

> 2022 Update: The Vagrant scripts have not recently been maintained, and so these instructions are moderately out of date. Most the team builds with VMs that are manually created and then automatically provisioned using the dependency scripts in `dependencies/`. Consider using that approach, or proceed here at your own peril.


## Original Vagrant Instructions

RStudio includes a script for creating a virtual machine using [Vagrant](https://www.vagrantup.com/). This is a convenient way to get a fully functioning development environment running without touching your host machine or installing dependencies manually. Here's how to get it running:

### Install a virtual machine provider

Our VM provisioning script supports [VirtualBox](https://www.virtualbox.org/wiki/Downloads) on any operating system. If you're using Windows, you can get increased performance by using [Hyper-V](https://technet.microsoft.com/en-us/windowsserver/dd448604.aspx). 

### Installing VirtualBox on Mac OS High Sierra or later

There is a frustrating permissions issue trying to install Virtual Box on later versions of Mac OS due to their permission granting GUI being broken. [This StackOverflow answer](https://apple.stackexchange.com/a/313660) worked for me, though:
> reboot in Recovery (command + option + r) mode and enter into the terminal: `spctl kext-consent add VB5E2TV963`

### Install Vagrant

Download the [Vagrant installer](https://www.vagrantup.com/downloads.html) for your platform.

### Clone RStudio 

Using git, clone the RStudio repo into a directory on your disk.

### Start the VM

Inside the RStudio directory, run the command:

    vagrant up

Wait a while while dependencies are compiled and installed on the virtual machine. This will take at least 15 minutes and possibly several hours depending on your machine's specifications.

# Building and Running

Once your virtual machine is up and running, you'll probably want to build RStudio. First, get an ssh prompt into the virtual machine:

    vagrant ssh

You'll find the RStudio sources mounted on `/rstudio`, and a folder `~/rstudio-build` configured CMake. To get an RStudio server running:

1. Build the UI by running `ant` or `ant draft` in `~/rstudio/src/gwt`. (note that `ant devmode` is not currently supported since it requires a GUI.)
2. Build RStudio by running `make` in `~/rstudio-build`
3. Start the server; run `rserver-dev` in `~/rstudio/build`

By default, the server runs on port 8787, and this port is forwarded to your local machine. You can therefore  open RStudio server on your host by going to `http://localhost:8787/`.

You will be prompted to log in; your username and password are both "vagrant". 

# Making Changes

The virtual machine's copy of the RStudio is mounted on `/rstudio` and is synchronized with the host copy, so you can change code either inside the virtual machine or on your host machine. 

If choose to edit files inside the virtual machine, you'll need to use a text-based editor (as the VM doesn't include a GUI). The virtual machine includes a pre-configured development environment using Vim, with the [YouCompleteMe](https://github.com/Valloric/YouCompleteMe) plugin providing [Clang](http://clang.llvm.org/)-based autocompletion for the C++ sources. 
