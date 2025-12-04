Visum 2026 utilizes Python 3.13.

The base install of Visum 2026 comes with Python 3.13, but it may be missing packages required for the OR Metro model. To install the necessary packages on Windows, complete the following steps:

1. Navigate to the Visum 2026 installation folder at "C:\Program Files\PTV Vision\PTV Visum 2026\" and then further to "Exe\Python\Lib\site-packages\" (or similar, it depends on your machine configuration)

1. Copy the full folder path to the "site-packages" folder

1. Open a "Command Prompt"

1. In the "Command Prompt", type: cd [FOLDER PATH COPIED IN STEP 2] 
 > This will set the "site-packages" folder as the working directory and the destination for library installs

1. Navigate to the "Python" folder 2 directories above "site-packages". Copy the full file path of the "python.exe" file by right clicking it and selecting "Copy as path"

1. In the command prompt, type: "[PYTHON.EXE PATH COPIED IN STEP 5]" -m pip install --target . [PACKAGE TO INSTALL]

1. Click Enter to install the package and repeat step 6 for all necessary packages