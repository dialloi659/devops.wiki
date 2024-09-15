 ```yml
trigger:
  branches:
    include:
      - dev
      - main
  paths:
    include:
      - 'src/frontends/ProjectDir'

pool:
  name: 'default'

variables:
  buildPlatform: 'Any CPU'
  buildConfiguration: 'Release'
  artifactName: 'dodifin-ui-pkg'
  websiteProject: './src/frontends/ProjectDir'
  websiteProjectOutput: './src/frontends/ProjectDir/artifact'
  artifactsDir: 'C:\agent\artifacts'

###################
# Restore - Build #
###################

steps:

# [Task] Install Node.js 20.10.x
- task: NodeTool@0
  displayName: 'Install Node.js 20.11.x'
  inputs:
    versionSpec: '20.11.x'

# [Task] Restore the website (npm install)
- task: Npm@1
  displayName: 'Restore the website (npm install)'
  inputs:
    command: 'install'
    workingDir: '$(websiteProject)'

# [Task] Build the website
- task: Npm@1
  displayName: 'Build the website'
  inputs:
    command: 'custom'
    workingDir: '$(websiteProject)'
    customCommand: run build
  

# Publish build artifacts v1
# Publish build artifacts to Azure Pipelines or a Windows file share.
# - task: PublishBuildArtifacts@1
#   inputs:
#     PathtoPublish: '$(websiteProjectOutput)' # string. Required. Path to publish. Default: $(Build.ArtifactStagingDirectory).
#     ArtifactName: '$(artifactName)' # string. Required. Artifact name. Default: drop.
#     publishLocation: 'FilePath' # 'Container' | 'FilePath'. Alias: ArtifactType. Required. Artifact publish location. Default: Container.
#     #MaxArtifactSize: '0' # string. Max Artifact Size. Default: 0.
#     TargetPath: '$(artifactsDir)' # string. Required when ArtifactType = FilePath. File share path. 
#     #Parallel: false # boolean. Optional. Use when ArtifactType = FilePath. Parallel copy. Default: false.
#     #ParallelCount: '8' # string. Optional. Use when ArtifactType = FilePath && Parallel = true. Parallel count. Default: 8.
#   # Advanced
#     #StoreAsTar: false # boolean. Tar the artifact before uploading. Default: false.

- task: PublishBuildArtifacts@1
  displayName: Publish build artifacts - Website
  inputs:
    PathtoPublish: '$(websiteProjectOutput)'
    ArtifactName: $(artifactName)
```