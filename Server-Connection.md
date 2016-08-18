Use ```FileSource``` create connection for SeaweedFS server, you can setting properties for this:

|Property|Example|Description|
|:------ |:----- |:--------- |
|host|```setHost("127.0.0.1")```|Target master server host.|
|port|```setPort(9333)```|Target master server port.|
|connectionTimeout|```setConnectionTimeout(5)```|Http connection timeout (in second).|
|statusExpiry|```setStatusExpiry(30)```|Server and topology status expiry (in second).|
|idleConnectionExpiry|```setIdleConnectionExpiry(60)```|Http connection idle expiry (in second).|
|maxConnection|```setMaxConnection(1000)```|Max http connection.|
|maxConnectionsPreRoute|```setMaxConnectionsPreRoute(100)```|Max connections pre route.|
|enableLookupVolumeCache|```setEnableLookupVolumeCache(true)```|Enable lookup volume cache.|
|lookupVolumeCacheExpiry|```setLookupVolumeCacheExpiry(120)```|Lookup volume cache expiry (in second).|
|lookupVolumeCacheEntries|```setLookupVolumeCacheEntries(10000)```|Lookup volume cache entries.|
|enableFileStreamCache|```setEnableFileStreamCache(true)```|Enable file stream cache.|
|fileStreamCacheEntries|```setFileStreamCacheEntries(8192)```|File stream cache entries.|
|fileStreamCacheSize|```setFileStreamCacheSize(1000)```|File stream cache size.|
|fileStreamCacheStorage|```setFileStreamCacheStorage(cacheStorage)```|File stream cache storage, implement interface ```HttpCacheStorage``` from Http client.|