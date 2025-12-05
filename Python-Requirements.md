Visum 2026 utilizes Python 3.13.

The base install of Visum 2026 comes with Python 3.13, but it may be missing packages required for the OR Metro model. To install the necessary packages on Windows, complete the following steps:

1. Navigate to the Visum 2026 installation folder at "C:\Program Files\PTV Vision\PTV Visum 2026\" and then further to "Exe\Python\" (or similar, it depends on your machine configuration)

1. Copy the full folder path to the "Python" folder

1. Open "Command Prompt" as an Administrator (Check Administrator privileges for writing to the C drive. If required, contact your IT department)

1. In the "Command Prompt", type: cd [FOLDER PATH COPIED IN STEP 2] 
 > This will set the "Python" folder as the working directory

1. Type in the command prompt: set PYTHONNOUSERSITE=1
> This will disable your machine's default pip installer and use Visum's

1. To check the pip being used, type in the command prompt: python -m pip --version
> The result should be: pip XX.X from [Path to Python folder from Step 1]\Lib\site-packages\pip (python 3.13)

1. To install a package, type in the command prompt: python -m pip install [Package to Install]

1. Click Enter to install the package and repeat step 7 for all necessary packages