Created folder c:\Simon\MinApi  
Using VS Code terminal move into this folder and run.  
`dotnet new webapi -minimal -n SixMinAPI`  

The above command creates a basic site that we can test with Postman or equiv.  
To start the API run the following   
`dotnet run`  

Add the following packages using these commands.  
`dotnet add package Microsoft.EntityFrameworkCore`  
`dotnet add package Microsoft.EntityFrameworkCore.Design`  
`dotnet add package Microsoft.EntityFrameworkCore.SqlServer`  
`dotnet add package AutoMapper.Extensions.Microsoft.DependancyInjection`  

This also makes use of docker.  
Installed docker from website (note need to restart windows after installation).  
In VS Code also added the Extension for docker.  
After install, run this to check all is ok.  
`docker --version`  
The above should just return the version installed. 


 
Next create the docker-compose.yaml file in the root directory of the project.  
In the terminal run.  
`docker-compose up -d`  
The first time this is run it will download various files.  
You can now run SSMS connecting to localhost with the sa account and password.  


Next we need to make use of user secrets.  
Use this to create the Db UserId and Password.  
`dotnet user-secrets init`  This just creates user secrets.  
`dotnet user-secrets set "UserId" "sa"`