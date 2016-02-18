Welcome to the LoadT wiki!

currently planning stage. no working code. just think for now.

## [[Plan | plan]]

for now

One LoadT can have only one LoadManager instance.

* one [[LoadManager]] type = JMeter
* one sort of sampler = [[HttpSampler]]
* one thread group = collection of sampler
* one loop controller = loop count
* console viewer
* local file saver

***

###Operation flow

Main : set Options -> LoadManager : prepare test -> perform test -> ProgressViewer [and/or ResultViewer] -> Calculator -> [StatisticResultViewer]-> ResultSaver

* separated thread([[Calculator]], [[ResultSaver]]) start in prepareTest(), which means these can access LoadManger Context.
* [[SystemInfoCollector]] runs in global context.

***

### [[LoadManager]]

Interface for real engine(eg.JMeter), can have multiple ProgressViewers & mutiple ResultViewers.
For several sort of real engines, [[LoadManagerType]] is needed.

***

### [[ResultCollecor]]

This has [[ResultListener]] list and [[Calculator]], When sampling data occurred, call ResultListener's sampleOccurred.

***

### [[ResultListener]]

* ResultViewer
* ProgressViewer
* ResultSaver
* [[ResultType]]
    * every sample
    * statistical, default

***

### [[ResultViewer]]

Interface for real result viewer, can have multiple ResultSavers.
Simple console viewer is being considered.

***

### [[ProgressViewer]]

Interface for real progress viewer, can be progress percentage viewer or n/N type viewer.
This might not be real viewer, just return value for other use(eg. web front end).

***

### [[ResultSaver]]

Local file, remote server (for distributed testing), db. For several sort of saving place and/or method, [[ResultSaverType]] is needed.

***

### [[Calculator]]

For statistical data calculation. May be CPU-intensive, separate thread.
Calculated result will be sent to listeners([[ResultViewer]])

***

###Options

These are stored in LoadManager's [[Context]]

* [[HTTP options| HttpOptions]]
* LoopCount, dafault 1
* Progress and/or Result Viewer type, default no viewers

These are stored in Global [[Context]]
* [[Save options| SaveOptions]], default no savers
* [[View options | ViewOptions]], default no viewers


***

###Collected data

* each sample ([[data fields | SampleData]])
* statistic data ([[data fields | StatisticData]])

    need calculating and storage for calculated result.

***

### [[WebFrontEnd | Web front end]]

* Restful
* return JSON