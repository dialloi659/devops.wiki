```yml
trigger:
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - 'src/backends/apis/dodifin'

pool:
  name: 'default'

variables:
  projectRootFolder: './src/backends/apis/dodifin/ProjectDir'
  solution: './src/backends/apis/dodifin/Project.Api.sln'
  buildPlatform: 'Any CPU'
  buildConfiguration: 'Release'
  apiProjectFile: './src/backends/apis/dodifin/ProjectDir.Api/ProjectDir.Api.csproj'
  artifactName: 'dodifin-api-pkg'
  # nugetConfigPath: './NuGet.config'

steps:
  # - task: NuGetToolInstaller@1
  
  # - task: NuGetAuthenticate@1


  # - task: NuGetCommand@2
  #   displayName: Restoring solution
  #   inputs:
  #     restoreSolution: $(solution)
  #     includeNuGetOrg: true
  #     feedsToUse: config
  #     nugetConfigPath: $(nugetConfigPath)


  - task: DotNetCoreCLI@2
    displayName: Build solution
    inputs:
      command: build
      arguments: --configuration $(buildConfiguration)
      projects: $(solution)


  - task: DotNetCoreCLI@2
    displayName: Project publish - API
    inputs:
      command: publish
      publishWebProjects: false
      zipAfterPublish: false
      projects: $(apiProjectFile)
      arguments: --configuration $(BuildConfiguration) --output $(build.artifactstagingdirectory)

  - task: PublishBuildArtifacts@1
    displayName: Publish build artifacts - API
    inputs:
      ArtifactName: $(artifactName)
      PathtoPublish: $(build.artifactstagingdirectory)

```