# Welcome!
This is the MongoDB distributed Caching wiki. In this page:

* [Usage](https://github.com/MarkCBB/Caching/wiki/Home/#usage)
* [Options](https://github.com/MarkCBB/Caching/wiki/Home/#options)
* [Performance notes](https://github.com/MarkCBB/Caching/wiki/Home/#performance-notes)

# Usage

1. You should create a TTL index in order to have a clean collection in your MongoDB cluster. You can run a command as the following example. ([Learn more](https://github.com/MarkCBB/Caching/wiki/Home/#removing-expired-values)).

`db.<collection_name>.createIndex( { "EffectiveExpirationTimeUtc": 1 }, { "name": "CacheTTLIndex", expireAfterSeconds: 0 } )`

To use it as a session store in a ASP.NET CORE project:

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
WIP

# Performance notes
## Ensuring index in queries
Is strongly recommended to create an index to these columns **in this order**: `_id`, `SlidingTimeTicks`, `AbsoluteExpirationTimeUtc`, `EffectiveExpirationTimeUtc `and `Value`.

Example:

`db.<collection_name>.createIndex( { "_id": 1, "SlidingTimeTicks": 1, "AbsoluteExpirationTimeUtc" : 1, "EffectiveExpirationTimeUtc": 1, "Value" : 1 }, {"name": "CacheIndex"})`

## Removing expired values
For performance reasons and to take the benefit of the [built-in TTL index in mongoDB](https://docs.mongodb.com/manual/tutorial/expire-data/#expire-data-from-collections-by-setting-ttl), this implementation does not check the expired values in every request or action. To keep the collection clean is strongly recommended to use the TTL index as is detailed in the first step of the usage section, or to define a process to delete the expired values (not recommended).