```C#

            var localTc = new LocalTc();

            var buildId = localTc.GetBuildParameter("build.id");

            localTc.SetBuildParameter("parameter.name", "value1");

            localTc.ChangeBuildStatus(BuildStatus.Success);

```