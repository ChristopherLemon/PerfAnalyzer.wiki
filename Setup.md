# **Setup**
The tool can be run within a Python environment, or can be built with PyInstaller to create a standalone directory, which can then simply be copied and used wherever required.
## Linux Setup
The tool does have some dependencies on lxml, which are required to run within the python environment or to build the standalone version. These can be installed as follows:  

    sudo apt-get install python-lxml  
    sudo apt-get install libxml2-dev libxslt-dev python-dev  

For python 3, the python3-dev package should be installed.

**Virtual Environment**
For Python 2

    virtualenv perf_profiler
    source ./perf_profiler/bin/activate
    pip install -r requirements_linux.txt

**Virtual Environment**
For Python 3

    virtualenv -p python3 perf_profiler
    source ./perf_profiler/bin/activate
    pip install -r requirements_linux_py36.txt

**Build redistributable in linux_dist directory**

    pyinstaller --distpath linux_dist server.spec

## Windows Setup

**Virtual environment**
For Python 2

    virtualenv perf_profiler
    perf_profiler\bin\activate.bat
    pip install -r requirements.txt

**Virtual Environment**
For Python 3

    virtualenv -p python3 perf_profiler
    source ./perf_profiler/bin/activate
    pip install -r requirements_py36.txt

**Build redistributable in windows_dist directory**

    pyinstaller --distpath windows_dist server.spec

## Perf Setup

If not already installed, perf will need to be installed. For Ubuntu: 

    apt-get install linux-tools-common linux-tools-generic linux-tools-`uname -r`

Next the perf_paranoid setting should be set to an appropriate value. Setting it to 0 or -1 gives provides the required functionality.

    sudo sh -c 'echo -1 >/proc/sys/kernel/perf_event_paranoid'

It may also prove useful to see the origin of kernel calls with

    sudo sh -c 'echo 0 >/proc/sys/kernel/kptr_restrict'
