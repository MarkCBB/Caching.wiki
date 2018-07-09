Welcome to the MongoDB Caching wiki!
This project is still in preview, but you can start trying, testing and providing feedback (that will be really appreciated).

The documentation that you'll find here is currently a draft, but I guess enough to get started.

# Usage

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

> **Do not rely on the index creation feature because probably will be removed. I'll go for an implementation in a package for tooling or for a complete documentation in the wiki detailing the best practices to build a well performant session database in mongoDB for this driver.**

To learn more about the session usage in .net core you can use this sample project available in its repository https://github.com/aspnet/Session/blob/master/samples/SessionSample/Startup.cs

# Performance notes
WIP

# Options documentation
WIP