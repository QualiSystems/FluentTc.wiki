Welcome to the FluentTc wiki!

### RemoteTc
Is the single entry point for all the TeamCity REST API methods with fluent API. 

Features:
* Supports paging on heavy queries
* Supports retrieve of additional properties with single call
* Fluent API with method changing with single entry point to all the methods

For example:

```C#
var builds = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuilds(
        _ => _.BuildConfiguration(x => x.Id("bt2"))
              .NotPersonal()
              .NotRunning()
              .Branch(_ => _.NotBranched()), 
        _ => _.Start(10).Count(5),
        _ => _.IncludeStartDate().IncludeFinishDate());


```