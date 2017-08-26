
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