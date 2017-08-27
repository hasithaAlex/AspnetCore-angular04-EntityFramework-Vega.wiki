
## With out using package manager install packages  
<pre>
> dotnet add package Microsoft.EntityFrameworkCore.SqlServer
> dotnet ef migrations add --help
</pre>

## Creating a DbContext
<pre>
using Microsoft.EntityFrameworkCore;
namespace vega.Persistence
{
    public class VegaDbContext : DbContext
    {
        public VegaDbContext(DbContextOptions-(VegaDbContext)- options) : base(options)
        {
            
        }        
    }
}
</pre>

## Add DbContext to Startup.cs
<pre>
 public void ConfigureServices(IServiceCollection services)
 {
      // Add DbContext here
      services.AddDbContext<VegaDbContext>(options => options.UseSqlServer(""));
            
      services.AddMvc();           
 }
</pre>

## using Configuration 
Edit appsettings.json to add database details to connect  
<pre>
{
  "ConnectionStrings":{
    "Default":"server=localhost; database=vega; user id=sa; password=MyComplexPassword"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
</pre>

## Add database connection to application

1st way 
<pre>
services.AddDbContext<VegaDbContext>(options => options.UseSqlServer(Configuration["ConnectionStrings:Default"]));
</pre>
2ed way
<pre>
services.AddDbContext<VegaDbContext>(options => options.UseSqlServer (Configuration.GetConnectionString ("Default")));
</pre>

## Todo the Migration 
<pre>
>dotnet ef migrations add InitialModel
>dotnet ef migrations remove
>dotnet ef database update
</pre>

## To downgrade the DB 
<pre>
>dotnet ef database update __migrationName__
>dotnet ef database update 0
</pre>

