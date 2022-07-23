### Basic informations

To build the project you'll need to use any C++ compiler.
* Windows (featured compiler is MSVC)
* Linux (featuerd compiler is g++)
* MacOS (featuerd compiler is clang)

Python in version at least 3.x.

### First setup on Windows

1. Clone the repository.
2. Enter the scripts directory and create the virtual enviroment for python.

```

```
If you decide to change the name of this directory please remember to update .gitignore or 
skip adding virtualenv directory to the repository everytime you're about to commit changes.
```

py -m venv env
cd env/Scripts/
.\activate
```

You might need to change the execution policy (depending on the terminal you're using) in this case open the terminal with administrator rights and use

```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

3. After you activated the virtual environment install go to engine's /script directory and run following command.

```
pip install -r requirements.txt
```

### First setup on Linux

### First setup on MacOS