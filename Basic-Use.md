# **Basic Use**
## Launch
**Inside the Python environment**  

    python server.py

**Within the dist/server redistributable directory**  

    ./perf_analyzer

Various settings can be changed, such as the browser and port number, with command line options. These options can be displayed with the --help argument.

## Submit Job
A basic example of a settings file is located in the ./dist/server/results directory.  

* From the Job submission window Expand the **Load Perf Settings** tab, and select the DD.settings file in the ./dist/server/results directory.  
* Expand the **Submit Perf Job** tab and click on the **Submit Perf Job** button.  
* Expand the **Monitor Running Jobs** tab, and wait for the notification to load DD.results.  
* Finally, expand the **Load Perf Profiles** tab, navigate to the ./dist/server/results directory and select the DD.results file.  

These results can now be visualized using the different views in the menu bar.

![](https://github.com/ChristopherLemon/PerfAnalyzer/blob/master/Wiki/Submit_page.gif)
