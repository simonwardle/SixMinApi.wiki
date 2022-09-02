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

This also makes use of docker