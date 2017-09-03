> From Zero to Hero - [Achilles Rasquinha](https://github.com/achillesrasquinha)

<p align="justify">
To the best of my knowledge, this will be the only page you'd ever require to install <a href="https://github.com/achillesrasquinha/candis">candis</a> right from scratch. This script also believes to be a foolproof setup to have <a href="https://github.com/achillesrasquinha/candis">candis</a> onto your system. <b>In case if you run into some problems, feel free to raise an issue <a href="https://github.com/achillesrasquinha/candis/issues">here</a></b>.
</p>
<p align="justify">
<b>NOTE:</b> To see if your Linux OS has been tested for the following script, check <a href="#tried-and-tested">here</a>. You're free to revise this page in order to add your Mac OS X version if you're successful with this script too (<em>psst</em>, helps others).
</p>

### Installation

First, open your Terminal (`Ctrl` + `Alt` + `T`)

* Keep your OS, up-to date
##### Debian-based Systems (Ubuntu)
```console
$ # Update, Upgrade, Distribution Upgrade
$ sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade
```

* Install [git](https://git-scm.com)
##### Debian-based Systems (Ubuntu)
```console
$ sudo apt-get install git
```

* ...and check if git has been correctly installed.
```console
$ git --version
```
You should then see the version information **only**.

#### Fetching candis via `git`

* Clone <a href="https://github.com/achillesrasquinha/candis">candis</a> (**Optional** - Add the `--recursive` flag to clone <a href="https://github.com/achillesrasquinha/candis-res">candis-res</a>, a repository with sample genomic data) using git.
```console
$ git clone --recursive https://github.com/achillesrasquinha/candis.git
```
This just goes ahead and pulls the source files from the remote git repository.

* Ensure you're pointing to candis's root directory
```console
$ cd candis
```

#### Adding candis to your Environment Variable
Add candis to your `$PYTHONPATH` Environment Variable as follows:
```console
$ # Add Environment Variable to ~/.bash_profile
$ echo "export PYTHONPATH=path/to/candis/candis:$PYTHONPATH" >> ~/.bash_profile
$ # Refresh ~/.bash_profile
$ source ~/.bash_profile                                                 
```
where `path/to/candis` is the absolute path to your candis source directory. Note that `$PYTHONPATH` points to candis's Python source directory (`path/to/candis/candis`) and not its root source directory (`path/to/candis`).

#### Dependency Requirements for both, Development and Production
<p align="justify">
<a href="https://github.com/achillesrasquinha/candis.git">candis</a>'s API (CLI as well as the RIA server) is built using <a href="https://www.python.org">Python</a> (3.6+); while from <em>Data Manipulation to Model Deployment</em> uses Python wrappers for <a href="https://www.r-project.org">R</a> and <a href="http://www.cs.waikato.ac.nz/ml/weka">WEKA</a> (which requires Java). In addition, <a href="https://github.com/achillesrasquinha/candis.git">candis</a> requires <a href="http://www.graphviz.org">graphviz</a> installed (to generate Graph Visualisations for models like Decision Trees, etc.).
</p>

### Running the candis Rich Internet Application (RIA)
Run candis as a module
```console
(venv) $ python -m candis
```
Open your favourite browser, type [localhost:5000](http://localhost:5000) on the address bar and press **Enter (Return)**. You should then see something like this.

<div align="center">
  <img src="http://i.imgur.com/MUGGpev.png" alt="candis-RIA" width="100%"/>
</div>

### Tried and Tested
<p align="justify">
<b>NOTE:</b> If you're attempting to revise this page after successfully installing and running candis, kindly add the required details in the following format only.
</p>

| Name         | Version     | By
|--------------|-------------|---
| Ubuntu       | 16.04.2 LTS | Achilles Rasquinha <br/> [@achillesrasquinha](https://github.com/achillesrasquinha), achillesrasquinha@gmail.com