# **Trace Perf Probe Events**
## Perf Probe
Perf probe can be used to attach dynamic trace events to user space or kernel space functions. The example given here is for creating a perf probe event associated with a user space function from an executable. An example of this might be to track the start and finish of specific tasks or loops.  

## Create Probe Events
The following example creates probe events on entry and exit from a user space function. It may be necessary to use sudo to have access to the perf probe events.
```
sudo perf probe -f -a a_function -x /path_to_executable/exe
sudo perf probe -f -a a_function%return -x /path_to_executable/exe
```
This creates the probe events probe_lib_exe:a_function and probe_lib_exe:a_function_1, which can be viewed with the command
```
sudo perf probe --list
```
Then perf record can be used to monitor these events. In the following, the entry and exit from a_function, alongside a profile of cycles.
```
sudo perf record -g -e probe_lib_exe:a_function,probe_lib_exe:a_function_1,cycles -c 1000000 /path_to_executable/exe exe-args
```

These events can also be visualized by PerfAnalyzer. They can also be viewed on a timeline as part of a trace profile, to see when and where the events occurred. To do this, the probe events can either be added in the **settings** tab as Trace events, or the raw perf data can be directly imported.