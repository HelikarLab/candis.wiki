> From Zero to Hero - [Achilles Rasquinha](https://github.com/achillesrasquinha)

<p align="justify">
To the best of my knowledge, this will be the only page you'd ever require to install <a href="https://github.com/achillesrasquinha/candis">candis</a> right from scratch. This script also believes to be a foolproof setup to have <a href="https://github.com/achillesrasquinha/candis">candis</a> onto your system. <b>In case if you run into some problems, feel free to raise an issue <a href="https://github.com/achillesrasquinha/candis/issues">here</a></b>.
</p>
<p align="justify">
<b>NOTE:</b> To see if your Mac OS X version has been tested for the following script, check <a href="#tried-and-tested">here</a>. You're free to revise this page in order to add your Mac OS X version if you're successful with this script too (<em>psst</em>, helps others).
</p>

### Installation

First, open your Terminal (Finder > Go (Menu Bar) > Utilities > Terminal)

#### TL;DR
```console
$ curl -sL bit.do/get-candis | python
```

* Install Xcode command-line tools
```console
$ xcode-select --install
```

<p align="justify">
When you execute the above command, a pop-up window will appear. Click on <b>Install</b> and then accept the terms and conditions (by clicking on <b>Agree</b>). Once downloaded and installed, click on <b>Done</b>.
</p>

#### Brewing

* Install [Homebrew](https://brew.sh/) - Mac OS X's package manager <br/> (Requires [Ruby](https://www.ruby-lang.org/en/downloads/) installed. To our luck, Ruby comes packaged with most Mac OS X systems)
> *On OS X El Capitan, Yosemite, Mavericks, and macOS Sierra, Ruby 2.0 is included. OS X Mountain Lion, Lion, and Snow Leopard ship with Ruby 1.8.7* - Ruby Lang [Documentation](https://www.ruby-lang.org/en/documentation/installation/#homebrew)

(Type `ruby --version` to check whether Ruby is available on your system)

```console
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

* Check whether **Homebrew** has been installed correctly
```console
$ brew doctor
```

You should then see - **Your system is ready to brew!** on your terminal screen

* Update **Homebrew** and its formulae
```console
$ brew update
```

#### Git

* Install [git](https://git-scm.com/) (Using Homebrew)
```console
$ brew install git
```

* ...and check if **git** has been correctly installed.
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

* Install Python 3 (Using Homebrew) <br/> (Comes with [`pip`](https://pip.pypa.io) - Python's Package Manager installed)
```console
$ brew install python3
```

* Install R (Using Homebrew)
```console
$ brew tap homebrew/science # Everything Science
$ brew tap caskroom/cask    # Homebrew's "drag-and-drop" alternative
$ brew cask install xquartz # X Window System (Using Homebrew Cask)
$ brew install r            # Install R
```

* Check if R is correctly installed
```console
$ R --version
```

* Install WEKA (Using Homebrew Cask)
```console
$ brew cask install weka
```
Homebrew Cask automatically handles the required dependencies for you.

* Install Graphviz (Using Homebrew)
```console
$ brew install graphviz
```

##### Installing R dependencies
* Run the `R/setup.R` script within the candis source directory as follows:
```console
$ cd R && Rscript setup.R && cd ..
```

##### Installing Python dependencies
###### Creating a Python Virtual Environment
<p align="justify">
We recommend you to install candis's Python Dependencies within a <a href="https://virtualenv.pypa.io"><code>virtualenv</code></a> (A <code>virtualenv</code> goes ahead and creates an isolated Python environment for you).
</p>

* Install and Create a `virtualenv` named **venv**
```console
$ pip3 install virtualenv    # Installs a Python Virtual Environment
$ virtualenv venv -p python3 # Creates  a Python Virtual Environment named `venv`
$ source venv/bin/activate   # Goes ahead and activates the Virtual Environment for you.
```

<p align="justify">
<b>ISSUE:</b> <a href="https://github.com/achillesrasquinha/candis">candis</a> uses <a href="https://github.com/fracpete/python-weka-wrapper">python-weka-wrapper</code></a> (which then uses the <a href="https://github.com/LeeKamentsky/python-javabridge/"><code>python-javabridge</code></a> library for running and accessing the Java Virtual Machine) to utilize everything (almost) WEKA has to offer. A quick warning is that <a href="https://github.com/achillesrasquinha/candis">candis</a> uses a bleeding-edge version of <a href="https://github.com/LeeKamentsky/python-javabridge/"><code>python-javabridge</code></a> (Check out <code>python-javabridge</code>'s <a href="https://github.com/LeeKamentsky/python-javabridge/issues/111">Issue #111</a>).
</p>

* First, install `numpy` (a dependency of `python-javabridge`)
```console
(venv) $ pip install numpy
```

* Now, simply install candis's Python Dependencies
##### For Production only
```console
(venv) $ pip install -r requirements.txt
```

##### For Development only
```console
(venv) $ pip install -r requirements-dev.txt
```

* Finally, candis uses [`matplotlib`](https://matplotlib.org) to render neat graphs. Hence, change `matplotlib`'s [backend](http://matplotlib.org/faq/usage_faq.html#what-is-a-backend) to `TkAgg`
```console
$ echo "backend: TkAgg" >> ~/.matplotlib/matplotlibrc
```

#### Dependency Requirements for Development
<p align="justify">
<a href="https://github.com/achillesrasquinha/candis.git">candis</a> comes with out-of-the-box precompiled JavaScript and CSS files. However if you're interested in building one yourself, you'd then require <a href="https://nodejs.org">Node.js</a> and <a href="http://sass-lang.com">SASS</a> as additional dependencies.
</p>

* Install Node.js (Using Homebrew) <br/> (Comes with `npm` - Node's Package Manager installed).
```console
$ brew install node
```

* Install SASS (as a Ruby Gem)
```console
$ gem install sass
```

#### Using Sample Data provided
[candis](https://github.com/achillesrasquinha/candis) comes with a [candis-res](https://github.com/achillesrasquinha/candis-res) directory that provides you some sample genomic data to start with. Simply:
```console
$ mkdir CRES && cp candis-res/CRES/* CRES
```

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

| Name         | Version | By
|--------------|---------|---
| Mac Sierra | 10.12.5 | Achilles Rasquinha <br/> [@achillesrasquinha](https://github.com/achillesrasquinha), achillesrasquinha@gmail.com