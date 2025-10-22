## IV. Backing services
## IV. 后端服务
### Treat backing services as attached resources
### 把后端服务(*backing services*)当作附加资源

A *backing service* is any service the app consumes over the network as part of its normal operation.
*后端服务*是指程序运行所需要的通过网络调用的各种服务，如数据库（[MySQL](http://dev.mysql.com/)，[CouchDB](http://couchdb.apache.org/)），消息/队列系统（[RabbitMQ](http://www.rabbitmq.com/)，[Beanstalkd](http://kr.github.com/beanstalkd/)），SMTP 邮件发送服务（[ Postfix](http://www.postfix.org/)），以及缓存系统（[Memcached](http://memcached.org/)）。

Examples include datastores (such as [MySQL](http://dev.mysql.com/) or [CouchDB](http://couchdb.apache.org/)), messaging/queueing systems (such as [RabbitMQ](http://www.rabbitmq.com/) or [Beanstalkd](http://kr.github.com/beanstalkd/)), SMTP services for outbound email (such as [Postfix](http://www.postfix.org/)), and caching systems (such as [Memcached](http://memcached.org/)).
类似数据库的后端服务，通常由部署应用程序的系统管理员一起管理。

Backing services like the database are traditionally managed by the same systems administrators as the app's runtime deploy.
除了本地服务之外，应用程序有可能使用了第三方发布和管理的服务。

In addition to these locally-managed services, the app may also have services provided and managed by third parties.
示例包括 SMTP（例如 [Postmark](http://postmarkapp.com/)），数据收集服务（例如 [New Relic](http://newrelic.com/) 或 [Loggly](http://www.loggly.com/)），数据存储服务（如 [Amazon S3](http://http://aws.amazon.com/s3/)），以及使用 API 访问的服务（例如 [Twitter](http://dev.twitter.com/), [Google Maps](https://developers.google.com/maps/), [Last.fm](http://www.last.fm/api)）。

Examples include SMTP services (such as [Postmark](http://postmarkapp.com/)), metrics-gathering services (such as [New Relic](http://newrelic.com/) or [Loggly](http://www.loggly.com/)), binary asset services (such as [Amazon S3](http://aws.amazon.com/s3/)), and even API-accessible consumer services (such as [Twitter](http://dev.twitter.com/), [Google Maps](https://developers.google.com/maps/), or [Last.fm](http://www.last.fm/api)).
**12-Factor 应用不会区别对待本地或第三方服务。** 对应用程序而言，两种都是附加资源，通过一个 url 或是其他存储在 [配置](./config) 中的服务定位/服务证书来获取数据。

**The code for a twelve-factor app makes no distinction between local and third party services.**
12-Factor 应用的任意 [部署](./codebase) ，都应该可以在不进行任何代码改动的情况下，将本地 MySQL 数据库换成第三方服务（例如 [Amazon RDS](http://aws.amazon.com/rds/)）。

To the app, both are attached resources, accessed via a URL or other locator/credentials stored in the [config](./config).
类似的，本地 SMTP 服务应该也可以和第三方 SMTP 服务（例如 Postmark ）互换。

A [deploy](./codebase) of the twelve-factor app should be able to swap out a local MySQL database with one managed by a third party (such as [Amazon RDS](http://aws.amazon.com/rds/)) without any changes to the app's code.
上述 2 个例子中，仅需修改配置中的资源地址。

Likewise, a local SMTP server could be swapped with a third-party SMTP service (such as Postmark) without code changes.
每个不同的后端服务是一份 *资源* 。

In both cases, only the resource handle in the config needs to change.
例如，一个 MySQL 数据库是一个资源，两个 MySQL 数据库（用来数据分区）就被当作是 2 个不同的资源。

Each distinct backing service is a *resource*.
12-Factor 应用将这些数据库都视作 *附加资源* ，这些资源和它们附属的部署保持松耦合。

For example, a MySQL database is a resource; two MySQL databases (used for sharding at the application layer) qualify as two distinct resources.
<img src="/images/attached-resources.png" class="full" alt="一种部署附加4个后端服务" />

The twelve-factor app treats these databases as *attached resources*, which indicates their loose coupling to the deploy they are attached to.
部署可以按需加载或卸载资源。

<img src="/images/attached-resources.png" class="full" alt="A production deploy attached to four backing services." />
例如，如果应用的数据库服务由于硬件问题出现异常，管理员可以从最近的备份中恢复一个数据库，卸载当前的数据库，然后加载新的数据库 -- 整个过程都不需要修改代码。

Resources can be attached to and detached from deploys at will.
For example, if the app's database is misbehaving due to a hardware issue, the app's administrator might spin up a new database server restored from a recent backup.
The current production database could be detached, and the new database attached -- all without any code changes.
