```C#
// Disable agent by IP
new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .DisableAgent(_ => _.Ip("127.0.0.1"));

// Enable agent by name
new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .EnableAgent(_ => _.Name("agent1"));

// Get project by ID
var project = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .GetProjectById("FluentTc");

// Create sub project with Id and Name
project = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .CreateProject(_ => 
      _.Name("New Project Name")
      .Id("newProjectId")
      .ParentProject(a => a.Name("FluentTc")));

// Create project by Name in Root
project = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
     .CreateProject(_ => _.Name("New Project Name"));

// Get connected Agents
var agents = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .GetAgents(h => h.Connected());

// Get disconnected, enabled and authorized agents
var enabledAuthorizedButDisconnectedAgents = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .GetAgents(h => h.Disconnected().Enabled().Authorized());

// Get builds queue from specific project by its ID
var buildQueue = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuildsQueue(_ => _.Project(__ => __.Id("OpenSourceProject")));

// Get builds queue from specific project by its ID and build configuration name
var buildQueue2 = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuildsQueue(
        __ =>
            __.Project(___ => ___.Id("OpenSourceProject"))
                .BuildConfiguration(b => b.Name("FluentTc")));

// Remove builds from queue by project Id recursively 
var connectedTc = new RemoteTc().Connect(_ => _.ToHost("tc"));
connectedTc.GetBuildConfigurationsRecursively("ProjectId")
    .ForEach(c => connectedTc.RemoveBuildFromQueue(__ => __.BuildConfiguration(___ => ___.Id(c.Id))));

// Get not personal builds, under build configuration bt2, under project OpenSourceProject, that ran on agent Agent01 on branch master
var builds = new RemoteTc().Connect(a => a.ToHost("tc").AsGuest())
    .GetBuilds(
        h =>
            h.BuildConfiguration(r => r.Id("bt2"))
                .NotPersonal()
                .Project(r => r.Name("OpenSourceProject"))
                .AgentName("Agent01")
                .Branch(b => b.Name("master")));

// Get personal builds with additional properties: StartDate, FinishDate and StatusText
builds = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuilds(_ => _.Personal(), _ => _.DefaultCount(),
        _ => _.IncludeStartDate().IncludeFinishDate().IncludeStatusText());

// Get 5 personal builds with default properties
builds = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuilds(_ => _.Personal(), _ => _.Count(5), _ => _.IncludeDefaults());

// Get 5 not personal builds from build configuration bt2 with default properties
builds = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuilds(_ => _.BuildConfiguration(x => x.Id("bt2")).NotPersonal().NotRunning(), _ => _.Count(5),
        _ => _.IncludeDefaults());

// Get specific build by ID (with all the properties)
build = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuild(_ => _.Id(123456));

// Get build configuration by ID
var buildConfiguration = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .GetBuildConfiguration(_ => _.Id("bt2"));

// Retrieves all the build configuration under a project
var buildConfigurations = new RemoteTc().Connect(_ => _.ToHost("tc").AsGuest())
    .GetBuildConfigurations(_ => _.Project(__ => __.Id("Trunk")));

// Retrieves all the build configuration under a project recursively
buildConfigurations = new RemoteTc().Connect(_ => _.ToHost("tc").AsGuest())
    .GetBuildConfigurations(_ => _.ProjectRecursively(__ => __.Id("Trunk")));

// Set build parameters on build configuration bt2
new RemoteTc().Connect(_ => _.ToHost("tc"))
    .SetParameters(_ => _.Id("bt2"),
        _ => _.Parameter("name", "value").Parameter("name2", "value"));

// Run build configuration bt2
new RemoteTc().Connect(_ => _.ToHost("tc"))
    .RunBuildConfiguration(_ => _.Id("bt2"));

// Run build configuration bt2 with custom build parameters
new RemoteTc().Connect(_ => _.ToHost("tc"))
    .RunBuildConfiguration(_ => _.Id("bt2"),
        _ => _.Parameter("name", "value").Parameter("name2", "value"));

// Run build configuration bt2 on specific agent
new RemoteTc().Connect(_ => _.ToHost("tc"))
    .RunBuildConfiguration(having => having.Id("bt2"), onAgent => onAgent.Name("agent1"));

// Run build configuration bt2 on specific agent with custom parameters
new RemoteTc().Connect(_ => _.ToHost("tc"))
    .RunBuildConfiguration(_ => _.Id("bt2"), _ => _.Name("agent1"),
        _ => _.Parameter("name", "value").Parameter("name2", "value"));

// Create build configuration under a project
buildConfiguration = new RemoteTc().Connect(_ => _.ToHost("tc"))
    .CreateBuildConfiguration(_ => _.Id("Trunk"), "config name");

// Retrieves all the projects
var allProjects = new RemoteTc().Connect(_ => _.ToHost("tc").AsGuest())
    .GetAllProjects();
```