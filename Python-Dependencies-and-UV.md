## What is a _Dependency_?
* Python is an open-source programming language with extensive community support. Even though there are many useful tools built into the 'out of the box' install of python, access to tools built by the python community are what make this programming language incredible. 
* Tools built by other developers (called packages) can be downloaded and used in your code. (NOTE: groups of packages are called Libraries)
* You cannot access these tools **unless** you download them; so your code is **dependent** on other libraries.
* One common method used to download dependencies is `pip install` but there are drawbacks to this method.
* In this course, we will use [**uv**](https://docs.astral.sh/uv/) as our python package installer and dependency manager.

## uv install
* In your terminal (from bash - so windows user must `wsl ~`), run the follow command: `curl -LsSf https://astral.sh/uv/install.sh | sh`
    * This will install uv as a standalone binary (not tied to Python interpreter) into your user executable directory and adds to PATH.

