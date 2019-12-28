Using a virtual environment is strongly recommended as it will help avoid clutter in your system-wide libraries.

This step involves three stages:
1. Installing a virtual environment
2. Creating a virtual environment
3. Activating the virtual environment

# Installing a virtual environment

1. Ensure you have `Python 3.6` and `pip` already installed. You can check by running `python --version`and `pip --version`.
2. If you're using a Python version older than 3.3, the module you need is `virtualenv`. If you don't have this already installed, run `pip install virtualenv`. If you are using version 3.3 or newer, the module you need is `venv` and it will already be installed for you — so you can skip this step.

# Create a virtual environment
1. In the command line, navigate to the folder that was created when you cloned the creator-documentation repository: `cd creator-documentation`
2. Now run `python3 -m venv env`
* If you're using an older version of Python, replace `python3` with `python2`.
* Replace `venv` with `virtualenv` if that is the module you are using (see previous section)
* In this example the name of the virtual environment is `env` but you can replace this with any name you like. 

If this ran successfully, you will notice a new folder with the virtual environment name within the repository folder on your computer. 

# Activating the virtual environment
1. Any time you want to work on documentation, you should activate the virtual environment by running `source env/bin/activate` replacing `env` with your own environment name. If this is successful, you will now see `(env)` at the start of the terminal line.
2. To deactivate and get out of your virtual environment, run `deactivate` and that will get you out.