##  use yeoman for create the project 
 <pre>
 > yo aspnetcore-spa
 > Angular --Enter
 > .csproj --Enter
</pre>

## Run your application 
<pre>
> dotnet run
</pre>

## Project Structure
* Controllers
* Views
* wwwroot (where we put public assets)
<pre>
 	 dist/main-client.js (commilat ion of angularJs to JS)
    	 dist/vender.js (commilation of other 3'ed party js libs)-	
    	 dist/vender.css (commilation of other 3'ed party css libs)
</pre>
* appsettings.json (to store application settings / old - web.config) 
* Program.cs (where the application starts)
* Startup.cs (where the application starts) 	
* ProjectName.csproj
* web.config (has configuration iis settings)
* webpack.config.js (bundler for client side code > how they process and where they shoud store)
* webpack.config.vendor.js (complie and configure other 3'ed party libs)
		

## Program.cs
<pre>
namespace WebApplicationBasic
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseIISIntegration()
                .UseStartup<Startup>()
                .Build();

            host.Run();
        }
    }
}
</pre>