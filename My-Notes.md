Created folder c:\Simon\MinApi  
Using VS Code terminal move into this folder and run.  
`dotnet new webapi -minimal -n SixMinAPI`  

The above command creates a basic site that we can test with Postman or equiv.  
To start the API run the following   
`dotnet run`  

You should be able to run swagger see below.  It will just open the demo weather forecast endpoint.  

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
`dotnet user-secrets ser "Password" "pa55w0rd!"`  


To create the Db and table based on the Command model run.   
`dotnet ef migrations add initialmigration`  
If the above gives an error you will just need to install this tool.  
`dotnet tool install --global dotnet-ef`  
The migration should work now.  This doesn't actually create the Db.  

To create the Db and table run this.  
`dotnet ef database update`  
Use SSMS to check, you should have a Db and a table.

After completing the code you can use swagger to test instead of Postman or ThunderClient.

https://localhost:7263/swagger/index.html

![image](https://user-images.githubusercontent.com/5845702/188180236-f68d0a28-b103-4125-83be-82273d4db7e9.png)  


If you already have an instance of SQL Server running on your PC then to connect via SSMS do this.  
![image](https://user-images.githubusercontent.com/5845702/188240879-d4a6ab8d-a1bc-40c4-9991-451274a1518c.png)

