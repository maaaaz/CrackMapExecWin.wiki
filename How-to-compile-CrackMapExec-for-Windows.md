##1. Set up the compilation environment
* [python-2.7.10.msi](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)
* [Git-2.6.1-32-bit.exe] (https://github.com/git-for-windows/git/releases/download/v2.6.1.windows.1/Git-2.6.1-32-bit.exe) to clone the impacket repo 
* crackmapexec prerequisities with `pip install --upgrade -r requirements.txt` 
* colorama `pip install colorama` 
* [VCForPython27.msi](http://www.microsoft.com/en-us/download/details.aspx?id=44266) to be able to compile the `pyinstaller` core module
* pyinstaller with `pip install pyinstaller`

##2. Monkey-Patch the original code (optional) or use the provided `crackmapexecwin.py` file in the `_src` folder
If you want to compile the original crackmapexec.py code:  
1. Remove references to Unix stuff like `os.geteuid()`, that don't make sense on Windows
2. Patch the code section related to term colors 
from 
```
from termcolor import cprint, colored
```
to
```
from termcolor import cprint, colored
import colorama
colorama.init()
```
Take a look at the [following link](http://stackoverflow.com/questions/21858567/why-termcolor-doesnt-work-in-python) for more information on that topic.

##3. Compile
`pyinstaller --clean --onefile crackmapexecwin.py`

##4. Profit
Find the working around 6MB executable in the created `dist` folder