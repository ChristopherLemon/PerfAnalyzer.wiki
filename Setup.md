# **Setup**
Performance data can be gathered for a Linux kernel version of 3.x or later, with the perf package installed and 
sufficient privileges to set the /proc/sys/kernel/perf_event_paranoid value to a suitable value. It is also possible to use PerfAnalyzer on a Windows system to conveniently perform remote profiling of a Linux system. The tool can be run within a Python 3 environment, or can be built with PyInstaller to create a standalone directory, which can then simply be copied to the locations required.  

## Linux Setup
There are some dependencies on lxml, which are required to run within the python environment or to build the standalone version. These can be installed as follows:  

    sudo apt-get install python-lxml  
    sudo apt-get install libxml2-dev libxslt-dev python3-dev  

**Create Python 3 Virtual Environment**

    virtualenv -p python3 perf_analyzer
    source ./perf_analyzer/bin/activate
    pip install -r requirements_linux_py36.txt
    
**Run in Python 3 environemnt**

    python server.py

**Build redistributable in linux_dist directory**

    pyinstaller --distpath linux_dist server.spec
    
**Run redistributable**

    cd linux_dist/server
    perf_analyzer

The version of Glibc on the build machine should not exceed that on the machines to be run on.

## Windows Setup

**Create Python 3 Virtual Environment**

    virtualenv -p python3 perf_analyzer
    perf_analyzer\Scripts\activate.bat
    pip install -r requirements_py36.txt
    
**Run in Python 3 environemnt**

    python server.py

**Build redistributable in windows_dist directory**

    pyinstaller --distpath windows_dist server.spec
    
**Run redistributable**

    cd windows_dist\server
    perf_analyzer

## Perf Setup

If not already installed, perf will need to be installed. For Ubuntu: 

    apt-get install linux-tools-common linux-tools-generic linux-tools-`uname -r`

Next the perf_paranoid setting should be set to an appropriate value. Setting it to 0 or -1 gives provides the required functionality.

    sudo sh -c 'echo -1 >/proc/sys/kernel/perf_event_paranoid'

It may also prove useful to see the origin of kernel calls with

    sudo sh -c 'echo 0 >/proc/sys/kernel/kptr_restrict'
