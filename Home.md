# Welcome!
This is the MongoDB distributed Caching wiki. In this page:

* [Usage](https://github.com/MarkCBB/Caching/wiki/Home/#usage)
* [Options](https://github.com/MarkCBB/Caching/wiki/Home/#options)
* [Performance notes](https://github.com/MarkCBB/Caching/wiki/Home/#performance-notes)

# Usage

1. Create the TTL index in your database. Running the following command MongoDB will remove periodically all expired values.

`db.<collection_name>.createIndex( { "EffectiveExpirationTimeUtc": 1 }, { "name": "CacheTTLIndex", expireAfterSeconds: 0 } )`

>For performance reasons, **this driver does not remove the old documents by default**. You should create a TTL index in order to clean the old values as is detailed above.
> * If you can't create the TTL index you can use another strategy to remove the old values in the database. [Learn more](https://github.com/MarkCBB/Caching/wiki/Home/#removing-expired-values).
> * Is strongly recommended to read the [performance notes](https://github.com/MarkCBB/Caching/wiki/Home/#performance-notes).

## To use it as a session store in a ASP.NET CORE project:
1. Make sure that you've created the TTL index as is detailed in the previous step.

2. In a .net core web project install the nuget packages [Microsoft.AspNetCore.Session](https://www.nuget.org/packages/Microsoft.AspNetCore.Session/) and [MarkCBB.Extensions.Caching.MongoDB](https://www.nuget.org/packages/MarkCBB.Extensions.Caching.MongoDB/).

3. In the `Startup` class set up the following:

```C#
public void ConfigureServices(IServiceCollection services)
{
(...)
	services.AddDistributedMongoDBCache(o =>
	{
		o.ConnectionString = "<enter a valid connection string>";
                o.DatabaseName = "<DatabaseName>";
                o.CollectionName = "<CollectionName>";
	});

	services.AddSession(o =>
	{
		o.IdleTimeout = TimeSpan.FromSeconds(60);
	});
(...)
}

public void Configure(IApplicationBuilder app)
{
(...)
	app.UseSession();
(...)
}
```

To learn more about the session usage in .net core you can use this sample project available in its repository https://github.com/aspnet/Session/blob/master/samples/SessionSample/Startup.cs

# Options
The following are all the options that you can set when you create the MongoDBCache.

Name|Description / Notes|Required|Default value
--- | --- | --- | ---
ConnectionString|Connection string to the database|Required|No default value.
DatabaseName|database name used to store the values|Not required|"NetCoreCache"
CollectionName|Name of the collection used to store the values|Not required|"CacheItems"
MaxRetries|Max retries in case of cluster exception (for example during the replica set election process). The default value combined with the default millis to wait means two minutes with one retry every half second|Not required|240
MillisToWait|Millis to wait in every retry in case of retry. The default value combined with the MaxRetries to wait 240 default means two minutes with one retry every half second|Not required|500
DeleteOldValues|If true the process will send a query in every request to the database to delete all expired elements. **Is strongly recommended to don't use this feature** and use the built-in TTL index [learn more](https://github.com/MarkCBB/Caching/wiki/Home/#removing-expired-values)|Not required|false

# Performance notes
## Ensuring index in queries
Is strongly recommended to create an index to these columns **in this order**: `_id`, `SlidingTimeTicks`, `AbsoluteExpirationTimeUtc`, `EffectiveExpirationTimeUtc `and `Value`. With this index queries can run as a **covered queries**, [learn more](https://docs.mongodb.com/manual/core/query-optimization/#covered-query).

Example:

`db.<collection_name>.createIndex( { "_id": 1, "SlidingTimeTicks": 1, "AbsoluteExpirationTimeUtc" : 1, "EffectiveExpirationTimeUtc": 1, "Value" : 1 }, {"name": "CacheIndex"})`

## Removing expired values
For performance reasons and to take the benefit of the [built-in TTL index in mongoDB](https://docs.mongodb.com/manual/tutorial/expire-data/#expire-data-from-collections-by-setting-ttl), by default this implementation does not check nor remove the expired values in every request to the database. To keep the collection clean is strongly recommended to use the TTL index as is detailed in the first step of the usage section.

But, as an alternative and if you don't have the possibility to create the TTL index, you can set the option DeleteOldValues to true. If this option is true, **in every request to the database (including queries)** a query to remove all expired values will be send to the database.