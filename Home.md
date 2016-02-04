Welcome to the LoadT wiki!

currently planning stage. no working code.

## [[Plan | plan]]

for now
* one [[LoadManager]] type = JMeter
* one sort of sampler = [[HttpSampler]]
* one thread group = collection of sampler
* one loop controller = loop count
* console viewer
* local file saver

***

###Operation flow

Main : set Options -> LoadManager : prepare test -> perform test -> ProgressViewer and/or ResultViewer -> ResultSaver
***

### [[LoadManager]]

Interface for real engine(eg.JMeter).

***
### [[ProgressViewer]]

***
### [[ResultViewer]]

***
### [[ResultSaver]]

***
###Options

* [[HTTP options| HttpOptions]]
* LoopCount
* Save file
* Progress and/or Result Viewer type
* Result collecting type
    * every sample
    * statistical

***

###Collected data

* each sample ([[data fields | SampleData]])
* statistic data ([[data fields | StatisticData]])

    need calculating and storage for calculated result.
        