These installation instructions were tested on Ubuntu running under WSL2.  They should work the same under a standalone Ubuntu install.

1. (Optional) Install WSL2. Follow the instructions at [Windows Subsystem for Linux Installation Guide for Windows 10.](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

2. After installing Ubuntu, launch it, setup a username and password then execute:

`sudo apt-get update`

3. Install the prerequisites for pythonBits:

`sudo apt-get install mediainfo`

`sudo apt-get install ffmpeg`

`sudo apt-get install mktorrent`

4. Install virtual environments, which will keep different python projects separated and prevent dependency conflicts:

`sudo apt-get install python3-venv`

5. Create a virtual environment for pythonbits:

`python3 -m venv pythonbits`

6. Activate the virtual environment:

`source pythonbits/bin/activate`

7. Install pythonBits:

`python3 -m pip install pythonbits`

Ensure it's installed with:

`pythonbits --version`
