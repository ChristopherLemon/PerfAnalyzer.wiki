# **Getting Started**
## Launch
**Inside the Python environment**  

    python server.py

**Within the dist/server redistributable directory**  

    ./perf_analyzer

Various settings can be changed, such as the browser and port number, with command line options. These options can be displayed with the --help argument.

## Run Perf Job
A simple perf job can be setup from the **Run Perf Job** menu by providing a job ID, the working directory, the path to the executable, and any command line arguments. The results are written to the ./perf_analyzer/results directory. A settings file is also automatically written to the same directory, which can be used to quickly run or edit the perf job later. Extra events can be added from the **Settings** menu tab, and it is possible to add any of the available perf events from this view. The **Monitor Running Jobs** tab reports when the job is complete. When complete, the profile data can then be loaded from the **Load Profile Results** menu by navigating to the ./perf_analyzer/results folder and selecting the _Job_id_.settings file. These results can then be analyzed using the different views described below.

![](https://github.com/ChristopherLemon/PerfAnalyzer/blob/master/Wiki/submit_page.png)

## Import Perf data
It is also possible to just run perf from the command line and import the results. For example, to create the profile of cycles and instructions, sampled every 1 million events, and output to the file job1.data run:
```
perf record -g -e cycles,instructions, -c 1000000 -o job1.data /path_to_executable/exe exe_args
```
The data can be imported from the **Import Perf / HPCToolKit Profile Data** menu by proving the path to the directory containting job1.data, and selecting the job1.data file.

<h2 class="underline-title">Trace View</h2>
View the sample trace for each process and thread in a job, as a function of time. This view can be used to detect parallel synchronization issues and unevenly distributed workloads. Two types of flamegraph can be
viewed over a dynamically selected time range: cumulative and trace. The cumulative flamegraph displays the total time spent in each call stack in the time range. The trace flamegraph displays each function call as a function of time, and includes the approximate call number to allow easy navigation between consecutive calls of the same function. The
call number is only approximate because it relies on hardware samples in each function call, and very brief function calls are therefore missed. The resolution can be improved by increasing the sample frequency (Hz) in the settings tab. The timelines
for each process are also displayed, with the cpu activity overlaid. If additional software trace events are enabled, or user defined probe events are added, these events will also be overlaid on the timelines.

<h2 class="underline-title">Event View</h2>
<h3>Standard Events</h3>
View sample data for a single event, for multiple processes\threads. This allows quick comparisons of the load balancing across all of the processes\threads,
and for multiple jobs if more than one results file is loaded. The flamegraph highlights the top ten hotspots for the reference process/thread,
which are also displayed in the bar charts below. The reference process/thread can be changed by clicking on the corresponding column of the bar chart,
or by setting it as the reference in the list of processes/threads. The flamegraph also provides a filter, to see the hotspots within a selected call stack.
Below is an example of a simple benchmark case.

<h3>Custom Event Ratios</h3>
For custom events that are ratios of other events the flamegraph displays the ratio for each function, with the colour scaled relative to the geometric average of the displayed data.

<h3>Event Diff</h3>
Profiles can be compared using the Diff buttons. In this case the flame graph shows the functions with the maximum differences, with the colour scaled relative to the positive or negative difference. Two types of diff can be performed:
function names or call stacks. The function names diff compares the total cost of the function from all calls, ignoring context. This can be useful when the call stacks are expected to be different, or when the function is called from many different
contexts. The call stack diff takes the calling context into account.

<h2 class="underline-title">Process View</h2>
View all of the events for all of the threads observed for a selected process. This allows quick comparisons of the load balancing across all threads within a process, for any event,
and for comparisons of different events within a process.

<h2 class="underline-title">Analysis View</h2>
General analysis allows for the viewing of arbitrary events plotted against each other. The functions can be grouped according to the ratio of the selected events, to help identify functions with particular numerical properties.
The analysis view allows the viewing of multiple processes/threads, multiple events, and multiple sets of results simultaneously.

<h2 class="underline-title">Custom Events</h2>
Several types of custom events can be created. The most useful is the custom event ratio, which can be used for the analysis of many properties such as memory bandwidth, floating point operations, and instructions per cycle. It is also possible to sum multiple events,
which may be useful for grouping similar events together. Finally there are derived events, which include the total accumulated events for processes or jobs, and sampled calls, which can be helpful for visualising the basic program structure using flamegraphs.

<h2 class="underline-title">Results Summary</h2>
The results summary contains information on the profiler settings used for the loaded results. This includes the event counters assigned for each event, and the total run times for the application.

<h2 class="underline-title">Settings</h2>
Allows the user to change the processor model, the monitored events, and parameters for the execution environment.

<h3>Perf Events</h3>
Perf events for can be defined in the <i>cpu</i>.events files. These can be stored in the location <i>path_to_perf_profiler</i>/perf_events folder. These can often change between perf versions, so may need to be modified. The events can
be edited by changing the event files, or by modifying the Edit Perf Events table in the Settings View. Information for creating
events can be found in the Intel® 64 and IA-32 Architectures Software Developer’s Manual, and from the perf list command.


