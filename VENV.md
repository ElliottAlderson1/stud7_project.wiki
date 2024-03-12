## Virtual Environments
- ```python3 -m pip install --upgrade pip --user``` - install and upgrade pip
   - ```-m``` - specifies module
- ```python3 -m venv <name>``` - creates a new virtual environment
- ```source <path to bin/activate>``` - Activates a virtual environment
- After creating a new virtual environment it is important to update pip.
   - ```pip install --upgrade pip``` - upgrade pip
- ```pip list``` - list installed packages
- ```pip install <module>``` - install listed module/s
- ```pip show <module>``` - show information about the module
- ```pip uninstall <module> -y``` - uninstall module
   - ```-r``` - used to specify a requirements file.
- ```pip freeze > <file>``` saves installed modules to specified file
- ```deactivate``` - deactivates the virtual environment
- There are global and local environments. When you are calling ```pip3/python3``` you are referring to the global environment. When you call ```pip/python``` you are referring to the local environment.

