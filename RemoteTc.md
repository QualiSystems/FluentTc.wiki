# RemoteTc methods

RemoteTc the single entry point for all the TeamCity REST API methods with fluent API. Below are some examples for using the FluentTc with its RemoteTc class. For full list of possibilities, explore it installing the package. 
**You'll be surprised how easy it is!**

### Connecting to TeamCity
**Connecting to TeamCity as a guest**
```C#
IConnectedTc connectedTc = new RemoteTc().Connect(a => a.ToHost("tc")
   .AsGuest())
```
**Connecting to TeamCity as specific user**
```C#
IConnectedTc connectedTc = new RemoteTc().Connect(a => a.ToHost("tc")
   .AsUser("MYUSERNAME", "MYPASSWORD"))
```

### Project operations
**Get all projects**
```C#
var allProjects = connectedTc.GetAllProjects();
```
**Get project by Id**
```C#
var project = connectedTc.GetProjectById("FluentTc");
```
**Create project with specific Name**
```C#
var project = connectedTc.CreateProject(_ => _.Name("New Project Name"));
```
**Create sub project with Id and Name**
```C#
project = connectedTc
    .CreateProject(_ => 
      _.Name("New Project Name")
      .Id("newProjectId")
      .ParentProject(a => a.Name("FluentTc")));
```
**Set project parameter**
```C#
connectedTc.SetProjectParameters(
    _ => _.Id("ProjectId"), 
    __ => __.Parameter("param1", "value1"));
```

**Set project's name and description**
```C#
connectedTc.SetProjectConfigurationField(
    having => having.Id("ProjectId"), 
    fields => fields.Name("New Name")
        .Description("New description));
```

**Move project to archive**
```C#
connectedTc.SetProjectConfigurationField(
    having => having.Id("ProjectId"), 
    fields => fields.Arvchive());
```


### Build configuration operations
**Get build configuration by Id**
```C#
BuildConfiguration buildConfiguration = conntectedTc.GetBuildConfiguration(_ => _.Id("bt2"));
```
**Get all the build configurations under a specific project**
```C#
BuildConfiguration buildConfigurations = connectedTc.GetBuildConfigurations(
    _ => _.Project(__ => __.Id("Trunk")));
```
**Get all the build configurations under a project recursively**
```C#
IList<BuildConfiguration> buildConfigurations = connectedTc.GetBuildConfigurations(
    _ => _.ProjectRecursively(__ => __.Id("Trunk")));
```
**Set build parameters on build configuration by its Id**
```C#
connectedTc.SetBuildConfigurationParameters(
    _ => _.Id("bt2"),
    _ => _.Parameter("name", "value")
        .Parameter("name2", "value"));
```

**Set build configuration's name and description**
```C#
connectedTc.SetBuildConfigurationField(
    _ => _.Id("BuildId"), 
    __ => __.Name("New name")
        .Description(description));
```

**Pause build configuration**
```C#
connectedTc.SetBuildConfigurationField(
    _ => _.Id("BuildId"), 
    __ => __.Paused());
```

**Unpause build configuration**
```C#
connectedTc.SetBuildConfigurationField(
    _ => _.Id("BuildId"), 
    __ => __.NotPaused());
```


**Run build configuration by its Id**
```C#
connectedTc.RunBuildConfiguration(_ => _.Id("bt2"));
```
**Run build configuration by its Id with custom build parameters**
```C#
connectedTc
    .RunBuildConfiguration(_ => _.Id("bt2"),
        _ => _.Parameter("name", "value").Parameter("name2", "value"));
```
**Run build configuration by its Id on specific agent**
```C#
connectedTc
    .RunBuildConfiguration(
        having => having.Id("bt2"), 
        onAgent => onAgent.Name("agent1"));
```
**Run build configuration by its Id on on branch**
```C#
connectecTc
    .RunBuildConfiguration(
         having => having.Id("bt2"),
         custom => custom.OnBranch("develop"));         
```
**Run build configuration by its Id on on branch**
```C#
connectecTc
    .RunBuildConfiguration(
         having => having.Id("bt2"),
         custom => custom.OnBranch("develop"));         
```

**Run build configuration by its Id on develop branch, with comment, as personal build, queue on top, rebuild all dependencies and clean sources**
```C#
connectecTc
    .RunBuildConfiguration(
         having => having.Id("bt2"), 
         custom => custom.OnBranch("develop")
                    .WithComment("personal build on develop")
                    .AsPersonal()
                    .QueueAtTop()
                    .RebuildAllDependencies()
                    .WithCleanSources());
```
**Create build configuration under a project**
```C#
BuildConfiguration buildConfiguration = connectecTc.CreateBuildConfiguration(
    _ => _.Id("Trunk"), "config name");
```
**Attach build configuration to template**
```C#
connectedTc.AttachBuildConfigurationToTemplate(
    _ => _.Name("FluentTc"), 
    "BuildTemplateId");
```
**Get investigation of build configuration by its Id**
```C#
Investigation investigation = connectedTc
    .GetInvestigation(_ => _.Id("fluentTc"));
```

# VCS Root operations
**Create a VCS root using anonymous authentication**
```C#
VcsRoot vcsRoot = connectedTc.CreateVcsRoot(vcsRoot => vcsRoot
                .AgentCleanFilePolicy(AgentCleanFilePolicy.AllIgnoredUntrackedFiles)
                .AgentCleanPolicy(AgentCleanPolicy.Always)
                .AuthMethod(AuthMethod.Anonymous)
                .Branch("refs/head/develop")
                .BranchSpec("+:refs/head/feature/*")
                .Id("VcsRootId")
                .IgnoreKnownHosts()
                .Name("VcsRootName")
                .Password("Password")
                .ProjectId("FluentTc")
                .CheckoutSubModule()
                .Url(new Uri("https://github.com/QualiSystems/FluentTc.git"))
                .UseAlternates()
                .Username("borismod")
                .UserNameStyle(UserNameStyle.AuthorName));
```

**Create a VCS root with SSH authentication **
```C#
VcsRoot vcsRoot = connectedTc.CreateVcsRoot(__ => __
                 .ProjectId("ProjectId")
                 .Id("VcsRootId")
                 .Name("VcsRootName")
                 .AuthMethod(AuthMethod.TeamcitySshKey)
                 .TeamcitySshKey("keyName");
```

**Attach VCS root to build configuration**
```C#
connectedTc.AttachVcsRootToBuildConfiguration(
                buildConfiguration => buildConfiguration.Id("BuildId"), 
                vcsRoot => vcsRoot.Id(vcsRoot.Id)
                                  .CheckoutRules("*=>src"));
```
### Build operations
**Get specific build by ID (with all the properties)**
```C#
Build build = connectedTc.GetBuild(_ => _.Id(123456));
```
**Get builds triggered by user**
```C#
List<Build> builds = connectedTc.GetBuilds(
    _ => _.TriggeredBy(
        __ => __.Username(Username)))
```
**Get not personal builds, under build configuration bt2, under project OpenSourceProject, that ran on agent Agent01 on branch master**
```C#
List<Build> builds = connectedTc
    .GetBuilds(
        h =>
            h.BuildConfiguration(r => r.Id("bt2"))
                .NotPersonal()
                .Project(r => r.Name("OpenSourceProject"))
                .AgentName("Agent01")
                .Branch(b => b.Name("master")));
```
**Get personal builds with additional properties: StartDate, FinishDate and StatusText**
```C#
builds = connectedTc.GetBuilds(_ => _.Personal(), 
       _ => _.IncludeStartDate()
            .IncludeFinishDate()
            .IncludeStatusText());
```
**Get 5 personal builds with default properties**
```C#
builds = connectedTc.GetBuilds(_ => _.Personal(), 
   _ => _.IncludeDefaults(), 
   _ => _.Count(5));
```
**Get 5 not personal builds from build configuration bt2 with default properties**
```C#
builds = connectedTc.GetBuilds(
   _ => _.BuildConfiguration(x => x.Id("bt2"))
       .NotPersonal().NotRunning(), 
          _ => _.IncludeDefaults(),
          _ => _.Count(5));
```
**Get last successful build by build configuration Id with changes**
```C#
connectedTc.GetLastBuild(
   _ => _.BuildConfiguration(__ => __.Id("FluentTc"))
      .Status(BuildStatus.Success),
   __ => __.IncludeChanges(c => c.IncludeComment()
                                 .IncludeFiles()
                                 .IncludeVcsRootInstance()));
```
### Agent operations

**Disable agent by IP**
```C#
connectedTc.DisableAgent(_ => _.Ip("127.0.0.1"));
```
**Enable agent by name**
```C#
connectedTc.EnableAgent(_ => _.Name("agent1"));
```
**Get connected agents**
```C#
var agents = connectedTc.GetAgents(
   _ => _.Connected());
```
**Get disconnected, enabled and authorized agents**
```C#
var enabledAuthorizedButDisconnectedAgents = connectedTc.GetAgents(
   _ => _.Disconnected()
      .Enabled()
      .Authorized());
```
### Build Queue operations
**Get builds queue**
```C#
List<Build> buildQueue = connectedTc.GetBuildsQueue();
```
**Get builds queue from specific project by its Id**
```C#
var buildQueue = connectedTc.GetBuildsQueue(
   _ => _.Project(
      __ => __.Id("OpenSourceProject")));
```
**Get builds queue from specific project by its ID and build configuration name**
```C#
var buildQueue2 = connectedTc
    .GetBuildsQueue(
        __ =>
            __.Project(___ => ___.Id("OpenSourceProject"))
                .BuildConfiguration(b => b.Name("FluentTc")));
```
**Remove builds from queue by project Id recursively**
```C#
connectedTc.GetBuildConfigurationsRecursively("ProjectId")
    .ForEach(c => connectedTc.RemoveBuildFromQueue(
        __ => __.BuildConfiguration(___ => ___.Id(c.Id))));
```

### Artifacts operations

**Download artifacts of latest successful build**
```C#
IBuild lastSuccessfulBuild = connectedTc.GetLastBuild(having => 
    having.BuildConfiguration(with => with.Id("FluentTc"))
        .Status(BuildStatus.Success))
    
IList<string> downloadedFiles = connectedTc.DownloadArtifacts(lastSuccessfulBuild.Id, 
    @"C:\DownloadedArtifacts");
```

**Download artifacts**
```C#
List<string> downloadedFiles = connectedTc.DownloadArtifacts(123, @"C:\DownloadedArtifacts");
```
**Download specific file from artifacts**
```C#
string downloadedFile = connectedTc.DownloadArtifacts(123, @"C:\DownloadedArtifacts", "binaries.zip");
```
### User operations
**Get all users**
```C#
List<User> users = connectedTc.GetAllUsers();
```
**Get user by username**
```C#
User user = connectedTc.GetUser(_ => _.Username("borismod"))
```

