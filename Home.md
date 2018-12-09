# ***PerfAnalyzer***
PerfAnalyzer is a lightweight tool for performance profiling of codes written in compiled languages such as C++ and Fortran. The tool originated from a need to analyze codes running on multiple processors and with multiple threads, whilst comparing the performance of different code designs. When combined with the Linux perf events interface, Flamegraphs proved to be an extremely neat way of visualizing the necessary data. The automation of the job submission process, the data analysis, and the visualization within a web browser, led to the PerfAnalyzer tool. The main options are described below:

<img src="https://github.com/ChristopherLemon/PerfAnalyzer/blob/master/Wiki/submit_page.png" width="100%">

<h3>Run Perf Job</h3>
Jobs can be submitted using any combination of mpi, lsf, and ssh. This allows a great deal of flexibility to run locally, or to submit jobs to different hosts, clusters, or remote servers.

<h3>Hardware Event Counters</h3>
Jobs can be submitted to monitor an application using Linux perf events. By default, when multiple events are monitored, several runs may be performed. This is to prevent multiplexing of events, so that the resulting data
can be easily understood. Different event counters are assigned to each event based on the estimated run time (provided by the user), and a crude estimate of the expected frequency of the event (not provided by the user). These
event counters are therefore set appropriately for each event to avoid an excessively large sample data set, whilst obtaining enough samples to obtain statistically robust data within each function.
If the approximate run time is not supplied by the user, the event counters will be set to a single value, which can be controlled by the <i>events per sample</i> parameter in the settings menu.

<h3>Application Profiling</h3>
In the standard mode a profile job is submitted by attaching perf to each process of the application. All threads will be monitored for each process of the application, and profiling data is obtained for
each of the individual processes/threads. The permissions required to run perf correctly depend on the value set in /proc/sys/kernel/perf_event_paranoid. It is recommended to run with
/proc/sys/kernel/perf_event_paranoid equal to either -1 or 0 for application profiling (i.e. sudo sh -c 'echo -1 >/proc/sys/kernel/perf_event_paranoid'),
to avoid the need to run perf as root. To associate kernel function calls with the applications call sites the value of /proc/sys/kernel/kptr_restrict should be set to 0.

<h3>System Wide Profiling</h3>
For system wide profiling perf is attached to one process on each node and monitors the activity on all cores of the node. In this case all of the threads running on each of the underlying cores are monitored, and profiling data is obtained for each individual core/thread.
To use system wide profiling it is recommended to set /proc/sys/kernel/perf_event_paranoid to either -1 or 0 (i.e. sudo sh -c 'echo -1 >/proc/sys/kernel/perf_event_paranoid'), to avoid the need to run perf as root.

<h3>Load Perf Job Settings</h3>
Each time a job is submitted, the settings used are saved to the <i>path_to_perf_profiler</i>/data folder, with the file name <i>job_name</i>.settings. These settings files can be loaded to restore the exact settings and events of a previous job. Because configuring the initial settings
can be a bit laborious, this makes submitting and editing further jobs much simpler.

<h3>Load Profile Results</h3>
Results can be viewed by loading one or more of the results files from the location <i>path_to_perf_profiler</i>/data, with the file name <i>job_name</i>.results. For comparisons between jobs, it is often useful to load them together,
to allow automatic differencing of the profiles.
Results with a large number of processes/threads and events will increase the overhead of viewing the associated data.

<h3>Import Perf / HPCToolkKit Profile Data</h3>
Raw Perf data can be read directly and converted to the format required by PerfAnalyzer. The absolute path to the data must be provided, and perf script is invoked on each selected perf
file (.data or .perf) selected, to process the data.
A database created by HPCToolKit can also be converted for use the PerfAnalyzer tool. This only works for standard profiles run with HPCToolKit, and not with trace profiles.
The base directory for the database should be selected, and the directory structure will be copied locally. If the profile was performed with a code structure analysis, the database
will contain accurate loop and source line analysis. The database can be converted using either Procedure, loop, or source level analysis, and the resulting flamegraphs and
charts are displayed at the corresponding level of detail. The flamegraph is also linked to a display of the source code from the database, to allow easy navigation between profiled
hotspots and the responsible code.

<h3>Monitor Running Jobs</h3>
Progress of the jobs can be seen in the monitor job progress tab. Any job submission errors will be reported in detail, and the progress of each submitted job is polled regularly to report 

