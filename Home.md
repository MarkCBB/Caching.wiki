# Welcome to the MongoDB Caching wiki!
In this page:

* [Usage as a .net core session provider](https://github.com/MarkCBB/Caching/wiki/Home/#usage-as-a-net-core-session-provider)
* [Options](https://github.com/MarkCBB/Caching/wiki/Home/_edit#options)
* [Performance notes](https://github.com/MarkCBB/Caching/wiki/Home/#performance-notes)

# Usage as a .net core session provider

1. In a .net core web project install the nuget packages [Microsoft.AspNetCore.Session](https://www.nuget.org/packages/Microsoft.AspNetCore.Session/) and [MarkCBB.Extensions.Caching.MongoDB](https://www.nuget.org/packages/MarkCBB.Extensions.Caching.MongoDB/).

1. In the `Startup` class set up the following:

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
Is strongly recommended to create an index to these columns **in this order**: `Key`, `SlidingTimeTicks`, `AbsoluteExpirationTimeUtc`, `EffectiveExpirationTimeUtc `and `Value`.

