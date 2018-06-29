## Change method Registration IServiceCollectioncan
```
    public IServiceProvider ConfigureServices(IServiceCollection services)
    {
        services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
        //IoC.Container.RegisterFromServiceCollection(services)
        IoC.Container.Populate(services);
        return IoC.Container.AsServiceProvider();
    }

### IoC.Container.RegisterFromServiceCollection(services) => IoC.Container.Populate(services);
```
## Add method IoC.Container.RegisterAssemblyTypes('endType')
```
    public interface IDemoService : IBaseService
    {
    }
    public interface IDemo2Service : IBaseService
    {
    }

    public class DemoService : IDemoService
    {
        public string Name { get; set; }


        public string Print(string name)
        {
            this.Name = name;
            return String.Concat("Hello", this.Name);
        }

    }
    public class Demo2Service : IDemo2Service
    {
        public string Name { get; set; }


        public string Print(string name)
        {
            this.Name = name;
            return String.Concat("Hello2", this.Name);
        }
    }
```
You can easily implement your own method to register all assembly types for a given assembly or set of assemblies.
The code would be along the lines of:
```
    public void ConfigureServices(IServiceCollection services)
    {
        //Get all class for assembly name end with key "Service"
        var assembly = Assembly.GetExecutingAssembly();
        IoC.Container.RegisterAssemblyTypes("Service", assembly);
        IoC.Container.RegisterAssemblyTypes("Repository", assembly); // Default "ReuseType.Transient"
        //Or With LifeScope
        //IoC.Container.RegisterAssemblyTypes("Service", assembly, ReuseType.Singleton);
    }
```
## Controller Inject Service
    public class ValuesController : ControllerBase
    {
        private readonly IDemoService _demoSrv;
        public ValuesController(IDemoService demoSrv)
        {
            this._demoSrv = demoSrv;
        }
    }