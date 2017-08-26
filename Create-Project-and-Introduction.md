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
                .UseKestrel() //use kestrel http web server
                .UseContentRoot(Directory.GetCurrentDirectory()) //telling about root of our application
                .UseIISIntegration() //enabling IIS Integration
                .UseStartup<Startup>() //Specify the startUp class
                .Build();

            host.Run();
        }
    }
}
</pre>

## Startup.cs
<pre>

namespace WebApplicationBasic
{
    public class Startup
    {
        public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }

        public IConfigurationRoot Configuration { get; }

        
        
        
        
        // This method gets called by the runtime. Use this method to add services to the container.
        /****this methord Used for Dependency injection*/
        public void **ConfigureServices**(IServiceCollection services)
        {
            services.AddDbContext<VegaDbContext>(options => options.UseSqlServer(""));
            
            // Add framework services.
            services.AddMvc();
            
        }
        /**********************end */
        
        
        
        
        
        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            /*****************This methord used to loggin*/    
            loggerFactory.AddConsole(Configuration.GetSection("Logging")); 
            loggerFactory.AddDebug();
            /*****************end */


            /*****************Configer request processing pipeline(only use in dev environment) */    
            if (env.IsDevelopment())/*****************If you in the developer environment*/    
            {
                /*****************Add developer exeception page*/    
                app.UseDeveloperExceptionPage();
                /*****************When you change client side files Web pack automatically 
                ******************compile that and push changes to web bowser*/
                app.UseWebpackDevMiddleware(new WebpackDevMiddlewareOptions {
                    HotModuleReplacement = true
                });
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
            }

            /*****************will be able to serve static files like images styles */    
            app.UseStaticFiles();

            /*****************according to request base on route it fowerd in to action and controller */
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");

                routes.MapSpaFallbackRoute(
                    name: "spa-fallback",
                    defaults: new { controller = "Home", action = "Index" });
            });
            
        }
    }
}
</pre>

## Environments 
* Development
* Staging 
* Productions
 
## .NET Watch Tool(recompile your C# code on the fly and deploy)
Edit .csproj file
<pre>
ItemGroup
    DotNetCliToolReference Include="Microsoft.DotNet.Watcher.Tools" Version="1.0.0" /
/ItemGroup
</pre>

run command to restore dependency in csproj
<pre>
> dotnet restore
> dotnet watch
> dotnet watch run
</pre>

