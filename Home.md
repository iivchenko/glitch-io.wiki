# Roadmap
## Milestone #1 - User Profile Service MVP
### Goal
Establish first domain serivice, practice CQRS template, establish solution infrastructure
### Tasks
* Create UserProfileService based on CQRS template
  * Define REST API (including temporary apis (mark them to delete in the future))
  * Define Domain model
  * Use table storage
  * Use unit tests
* Create primitive blazor app to view, manage profiles but wit solid base for futrue
  * Google overal balzor guidelines
  * Goold which css framework to use
  * Establish profile pages
  * Establish game dev profile pages
* Build & Deploy pipelines
  * Use bicep 
  * Use github actions 
  * Create github action to automatically build solution
  * Create github action to manually deploy solution to any target
  * Create github action to manually deploy solution to any susu target 
* Update documentation
	
## Milestone #2 - Inentity Service MVP
### Goal
Practice&Establish authentication
### Tasks
* Create Inentity Service
  * Create Service
  * Extend build & deploy pipelines
  * Use REST
  * Use CQRS template
  * Use Table Storage
* Implement simple Register functionality
* Implement simple Login functionality
### Links
* [Auth in Blazor WebAssembly](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/webassembly/?view=aspnetcore-6.0)
* [State Mamagement in Blazor](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/app-state?view=aspnetcore-6.0)
* [Investigation story](https://github.com/iivchenko/glitch-io/issues/2)
## Milestone #3 - Game Service MVP
### Goal
### Tasks
* Create Game Service
  * Create Service
  * Use REST
  * Use CQRS template but with modifications
    * User abstract repository
 * Use MSSQL for game metadata
* Create game list UI
* Create game profile UI
* Link game profile UI to game dev profile
* Extend build & deploy pipelines
* Update documentation
	
## Milestone #4 - Game Upload/Download
### Goal
Implement game package upload and download for different platforms
### Tasks
* Define folder/file structure
* Extend Game Service (upload/download)
  * Use File Storage
* Extend Web App (upload/download)
* Exend deployment pipeline
### Links
* [Blazor file upload](https://learn.microsoft.com/en-us/aspnet/core/blazor/file-uploads?view=aspnetcore-6.0&pivots=server)
* [Another Blazor file upload](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-6.0)
## Milestone #X - Web Admin
### Goal
Establish authorization, create admin's/moderator's tool


### Usorted task
* Implement web game play in the Browser
* Implement Profile Avatar picture
* Functional tests
* send email when user profile created??