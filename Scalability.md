A [performance test](#performanceTest) was conducted to determine the wait time for processing data of increasingly large files. The test used files created from the implementation’s file generator (accessible from Webroot/file-generator/index.html). As expected, with regular increase to the number of links, the wait time and size of the data passed from server to client increased quadratically. This is indicative of the fact that comparison data is formed by comparing each match from the first file with that of the second. The figure below shows a comparison of the number of links in each file to the time the implementation needed to process and return data to the browser.

![table showing scalability results](https://github.com/downloads/tgiunipero/silk-visualisations/scalability-table.png)

Tests using two files of 25,000 links (~8 MB) were unsuccessful. Two attempts were made. The browser received an empty HTTP status 200 response after 15 minutes, with the server log reporting, “WARNING: Interrupting idle Thread: http-thread-pool-8080-(4).” The computer’s CPU was not thrashing however, and there was still available RAM. The suspected cause of the problem is that the browser places a limit on the time to respond to an AJAX query. (Tests were performed using the Firefox browser, version 5. In both attempts, the response time was recorded at exactly 15m01s.)

Continued work would include an investigation into the bottlenecks that arise when processing larger files, i.e., browser memory, Java heap space, time constraints. This could begin with efforts to determine the cause of the above-mentioned problem. Additional testing should include profiling tests of Java heap space consumed by the server, and accumulated memory placed on the browser when multiple visualisations are produced in succession.

Steps can be taken to improve efficiency. Confidence scores can be abridged upon initial parsing, rather than storing the full-length float values and abridging as needed in later stages. The `DataParser`’s `generateFileComparisonData` method should be reviewed to determine if there are ways to improve its time complexity. It currently contains five nested for loops (!), which lead to long processing times for larger files.

<a name="performanceTest"/>
# Performance Testing

The scenario for the performance test involved a selection of two files and clicking “Render chart.” Sample files were created using the implementation’s file generator (accessible from _Webroot_/file-generator/index.html). Specifications for the file generator and interface were:

* the number of shared matches = 2/3 the number of total matches
* the number of shared matches with equal confidence scores = 1/2 the number of shared matches
* grouping number set to default value of 70

This test was performed on a computer with a 2.4 GHz Intel Core 2 Duo processor, with 4 GB of memory. Times and data sizes were recorded using the Firebug add-on for Firefox.

<table>
  <tr>
    <td><strong>Number of links</strong> (each file)</td>
    <td>100</td>
    <td>500</td>
    <td>1000</td>
    <td>2000</td>
    <td>5000</td>
    <td>10,000</td>
    <td>15,000</td>
    <td>20,000</td>
    <td>25,000</td>
  </tr>
  <tr>
    <td><strong>File size</strong> (each file)</td>
    <td>32 KB</td>
    <td>160 KB</td>
    <td>320 KB</td>
    <td>640 KB</td>
    <td>1.61 MB</td>
    <td>3.21 MB</td>
    <td>4.83 MB</td>
    <td>6.45 MB</td>
    <td>8.07 MB</td>
  </tr>
  <tr>
    <td><strong>Data size</strong> (sent to browser)</td>
    <td>8.1 KB</td>
    <td>38.5 KB</td>
    <td>76.6 KB</td>
    <td>154.9 KB</td>
    <td>388.2 KB</td>
    <td>775 KB</td>
    <td>1.1 MB</td>
    <td>1.5 MB</td>
    <td></td>
  </tr>
  <tr>
    <td><strong>Time</strong></td>
    <td>30ms</td>
    <td>645ms</td>
    <td>2.02s</td>
    <td>5.49s</td>
    <td>33.52s</td>
    <td>2m22s</td>
    <td>6m32s</td>
    <td>11m56s</td>
    <td>15m01s*</td>
  </tr>
</table>

*The browser received an empty HTTP status 200 response.

**See Also:** [Overview](/tgiunipero/silk-visualisations/wiki/Overview), [Visual Models](/tgiunipero/silk-visualisations/wiki/Visual-Models), [System Architecture](/tgiunipero/silk-visualisations/wiki/System-Architecture), [Evaluation](/tgiunipero/silk-visualisations/wiki/Evaluation)