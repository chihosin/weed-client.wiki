[![GitHub Release](http://img.shields.io/badge/Release-0.7.2.RELEASE-brightgreen.svg)](https://github.com/lokra-platform/seaweedfs-client/releases/tag/0.7.2.RELEASE)

This Java client is encapsulates the functionality full of the SeaweedFS API and provides a simple interface.

For performance, we make some progress:
* Include [Ehcache](https://github.com/ehcache/ehcache3) and used it for cached lookup volume.
* Include [HttpClient](https://github.com/apache/httpclient) Connection Pool for handle HTTP request.
* Volume server location load balance.
* Heuristic cache is used for fetch file stream.
* Auto switch leader server (master) at failover.