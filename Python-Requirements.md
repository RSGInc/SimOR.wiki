# Primary Visum Package Installation Procedure

### Packages Requiring Installation
* tables
* pandas
* os
* openmatrix

Visum 2026 utilizes Python 3.13.

The base install of Visum 2026 comes with Python 3.13, but it may be missing packages required for the OR Metro model. To install the necessary packages on Windows, complete the following steps:

Note: The following procedure may target other Python 3.13 installations on your machine. If you are running into issues, see the secondary package installation instructions.

1. Navigate to the Visum 2026 installation folder at "C:\Program Files\PTV Vision\PTV Visum 2026\" and then further to "Exe\Python\" (or similar, it depends on your machine's configuration)

1. Copy the full folder path pointing to the "Python" folder

1. Open a "Command Prompt" as an Administrator (Check Administrator privileges for writing to the C drive. If required, contact your IT department). Search cmd in the main search bar, right-click "Command Prompt", and then click "Run as Administrator"

1. Set the "Python" folder as the working directory. In the command prompt, type: cd [FOLDER PATH COPIED IN STEP 2]

1. Check if the "Scripts" folder is present in the Python folder. If not, go to Step 6, if so, go to Step 8.

1. Copy "get-pip.py" from the /_setup folder located in the model directory into the /Python folder (the current working directory).

1. Install pip. Type: python get-pip.py

1. Disable your machine's default pip installer to use Visum's instead. Type in the command prompt: set PYTHONNOUSERSITE=1 

1. Check the pip installer being used. The result should be: pip XX.X from [Path to Python folder from Step 1]\Lib\site-packages\pip (python 3.13). Type in the command prompt: python -m pip --version

1. To install a package, type in the command prompt: python -m pip install [Package to Install]

1. Click Enter to install the package and repeat step 10 for all necessary packages


# Secondary Visum Package Installation Procedure

Visum 2026 utilizes Python 3.13.

The base install of Visum 2026 comes with Python 3.13, but it may be missing packages required for the OR Metro model. To install the necessary packages on Windows, complete the following steps:

1. Navigate to the Visum 2026 installation folder at "C:\Program Files\PTV Vision\PTV Visum 2026\" and then further to "Exe\Python\" (or similar, it depends on your machine's configuration)

1. Open a Command Prompt as an Administrator and type: cd [Path to the Python folder]

1. Check if the "Scripts" folder is present in the Python folder. If not, go to Step 4, if so, go to Step 6.

1. Copy "get-pip.py" from the /_setup folder located in the model directory into the /Python folder (the current working directory).

1. Install pip. Type: python get-pip.py

1. To install the packages themselves and avoid the Users Python installations, type: python -m pip --isolated install [package name] --force-reinstall

1. Reopen Visum if it is already open to reset the package in the environment
