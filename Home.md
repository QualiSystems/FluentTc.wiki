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
For more examples about RemoteTc see: [https://github.com/QualiSystems/FluentTc/wiki/RemoteTc](https://github.com/QualiSystems/FluentTc/wiki/RemoteTc)

### LocalTc
Is the single entry point accessing the current context within TeamCity runner. Is ideal for writing console applications to be executed from TeamCity steps. 

Features:
* Get/set of any build parameter
* Accessing the list of changes
* Change build status
* Publish artifacts

Example:
```C#
var localTc = new LocalTc();

var buildId = localTc.GetBuildParameter("build.id");

localTc.SetBuildParameter("parameter.name", "value1");

```
For more examples about LocalTc see: [https://github.com/QualiSystems/FluentTc/wiki/LocalTc](https://github.com/QualiSystems/FluentTc/wiki/LocalTc)