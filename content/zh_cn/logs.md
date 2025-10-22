## XI. Logs
## XI. 日志
### Treat logs as event streams
### 把日志当作事件流

*Logs* provide visibility into the behavior of a running app.
*日志* 使得应用程序运行的动作变得透明。

In server-based environments they are commonly written to a file on disk (a "logfile"); but this is only an output format.
在基于服务器的环境中，日志通常被写在硬盘的一个文件里，但这只是一种输出格式。

Logs are the [stream](https://adam.herokuapp.com/past/2011/4/1/logs_are_streams_not_files/) of aggregated, time-ordered events collected from the output streams of all running processes and backing services.
日志应该是 [事件流](https://adam.herokuapp.com/past/2011/4/1/logs_are_streams_not_files/) 的汇总，将所有运行中进程和后端服务的输出流按照时间顺序收集起来。

Logs in their raw form are typically a text format with one event per line (though backtraces from exceptions may span multiple lines).
尽管在回溯问题时可能需要看很多行，日志最原始的格式确实是一个事件一行。

Logs have no fixed beginning or end, but flow continuously as long as the app is operating.
日志没有确定开始和结束，但随着应用在运行会持续的增加。

**A twelve-factor app never concerns itself with routing or storage of its output stream.**
**12-factor应用本身从不考虑存储自己的输出流。**

It should not attempt to write to or manage logfiles.
不应该试图去写或者管理日志文件。

Instead, each running process writes its event stream, unbuffered, to `stdout`.
相反，每一个运行的进程都会直接的标准输出（`stdout`）事件流。

During local development, the developer will view this stream in the foreground of their terminal to observe the app's behavior.
开发环境中，开发人员可以通过这些数据流，实时在终端看到应用的活动。

In staging or production deploys, each process' stream will be captured by the execution environment, collated together with all other streams from the app, and routed to one or more final destinations for viewing and long-term archival.
在预发布或线上部署中，每个进程的输出流由运行环境截获，并将其他输出流整理在一起，然后一并发送给一个或多个最终的处理程序，用于查看或是长期存档。

These archival destinations are not visible to or configurable by the app, and instead are completely managed by the execution environment.
这些存档路径对于应用来说不可见也不可配置，而是完全交给程序的运行环境管理。

Open-source log routers (such as [Logplex](https://github.com/heroku/logplex) and [Fluentd](https://github.com/fluent/fluentd)) are available for this purpose.
类似 [Logplex](https://github.com/heroku/logplex) 和 [Fluentd](https://github.com/fluent/fluentd) 的开源工具可以达到这个目的。

The event stream for an app can be routed to a file, or watched via realtime tail in a terminal.
这些事件流可以输出至文件，或者在终端实时观察。

Most significantly, the stream can be sent to a log indexing and analysis system such as [Splunk](http://www.splunk.com/), or a general-purpose data warehousing system such as [Hadoop/Hive](http://hive.apache.org/).
最重要的，输出流可以发送到 [Splunk](http://www.splunk.com/) 这样的日志索引及分析系统，或 [Hadoop/Hive](http://hive.apache.org/) 这样的通用数据存储系统。

These systems allow for great power and flexibility for introspecting an app's behavior over time, including:
这些系统为查看应用的历史活动提供了强大而灵活的功能，包括：

* Finding specific events in the past.
* 找出过去一段时间特殊的事件。

* Large-scale graphing of trends (such as requests per minute).
* 图形化一个大规模的趋势，比如每分钟的请求量。

* Active alerting according to user-defined heuristics (such as an alert when the quantity of errors per minute exceeds a certain threshold).
* 根据用户定义的条件实时触发警报，比如每分钟的报错超过某个警戒线。
