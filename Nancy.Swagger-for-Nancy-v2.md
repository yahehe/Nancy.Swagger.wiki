NuGet Package to use: [Nancy.Swagger 2.2.0-alpha (Not Deployed Yet)](https://www.nuget.org/packages/Nancy.Swagger/2.2.0-alpha)

Once you have included the necessary packages in your NancyFx project and configured your bootstrapper and modules, you can start creating the metadata for your routes.

## Describing Using Builders
The original way to describe your routes is to use the builder methods. 
To get started, you need to create a <ModuleName>MetadataModule that extends MetadataModule<PathItem>.
For example, if you wanted to create a metadata module for your 'HomeModule', you would do the following:
   
    public class HomeMetadataModule : MetadataModule<PathItem>
    {
        public HomeMetadataModule()
        {

        }
    }

Next, you will want to actually describe your routes. You will want to make sure that your routes have names in the actual NancyModule. For example, if you wanted to have a GetUsers route in HomeModule, it should look something like this, with the last parameter being the name:

    Get("/users", _ => new[] { new User { Name = "Vincent Vega", Age = 45 } }, null, "GetUsers");

You will then want to return to your MetadataModule and start the describing function. The GetUsers description would look like the following: 

    public class HomeMetadataModule : MetadataModule<PathItem>
    {
        public HomeMetadataModule()
        {
            Describe["GetUsers"] = description => description.AsSwagger(
                with => with.Operation(
                    op => op.OperationId("GetUsers")
                            .Tag("Users")
                            .Summary("The list of users")
                            .Description("This returns a list of users from our awesome app")
                            .Response(r => r.Schema<User>().Description("The list of users"))));
        }
    }

_Note: It is important that the string index in `Describe["string"]` matches the name of the route, so it will be mapped correctly._


## Describing Using SwaggerMetadataModule
The SwaggerMetadataModule class is designed as a wrapper around the Builders to allow for ease of creating descriptions using concrete functions; it also provides some extra utilities to make your describing process, such as adding tags to an entire module and adding extra models.
To get started, you still need to create a separate MetadataModule, but this time you will extend SwaggerMetadataModule.
For example, if we wanted to create a ServiceDetailsMetadataModule, we would do the following.

    public class ServiceDetailsMetadataModule : SwaggerMetadataModule
    {
        public ServiceDetailsMetadataModule(ISwaggerModelCatalog modelCatalog, ISwaggerTagCatalog tagCatalog) :base (modelCatalog, tagCatalog)
        {

        }
    }

_Note: ISwaggerModelCatalog and ISwaggerTagCatalog are already registered with Nancy by Nancy.Swagger to be used for dependency injection, so you don't need to worry about instantiating them._

You will still need to make sure to have a name for your route in the NancyModule. For example, if you wanted to create a route for getting a service's details, you would do the following:

    Get("/details", _ => new ServiceDetails(), null, "GetDetails");

And then you would return to the MetadataModule to describe the route. The GetDetails description would like: 

        public ServiceDetailsMetadataModule(ISwaggerModelCatalog modelCatalog, ISwaggerTagCatalog tagCatalog) :base (modelCatalog, tagCatalog)
        {

            RouteDescriber.DescribeRoute<ServiceDetails>("GetDetails", "", "Get Details", new[]
            {
                new HttpResponseMetadata {Code = 200, Message = "OK"}
            });
        }
    }

_Note: It is important that first string parameter in `DescribeRoute` matches the name of the route, so it will be mapped correctly._


## Describing Using Nancy.Swagger.Annotations
If you would prefer to not create a separate MetadataModule class for each NancyModule, you can use the annotations approach to mark up your routes in the NancyModule class. 

First, you will need to add one more package/reference to your project: [Nancy.Swagger.Annotations 2.2.0-alpha (Not Deployed Yet)](https://www.nuget.org/packages/Nancy.Swagger.Annotations/2.2.0-alpha)

_Note: In Swagger.Nancy.Annotations current state, it does not do everything that Nancy.Swagger does for routes. Future work should be done to make the Annotations approach more of a wrapper around Nancy.Swagger's default metadata provider._

Once you've done that, adding annotations for the route descriptions is pretty simple.
You will want to make sure that each of your routes defined has its own separate function, so that you can apply the annotations directly to it. For example, here's what a Module might look like without the annotations:

    public class HomeModule : NancyModule
    {
        public HomeModule()
        {
            Get("/users", _ => GetUsers(), null, "GetUsers");

            Post("/users", _ =>
            {
                var user = this.Bind<User>();
                return PostUser(this.Bind<User>());
            });
        }

        private IEnumerable<User> GetUsers()
        {
            return new[] {new User {Name = "Vincent Vega", Age = 45}};
        }

        private User PostUser(User user)
        {
            return user;
        } 
    }

And then you can add the annotations to the functions to start describing them. Most importantly, you will need to provide the data to map the description back to the actual route. 
This can be done using `[Route("[Name]")]` or `[Route(HttpMethod.[Method], "[Path]")]`, where [Name], [Method], and [Path] would need to match exactly what you defined for the route. (The Named attribute will take priority over the Method/Path attribute, so that is the preferred usage; you can also use both, with the Method/Path attribute there just to provide extra contextual information.)
After that, you can start adding the necessary information to describe the route. 

    public class HomeModule : NancyModule
    {
        public HomeModule()
        {
            Get("/", _ => Response.AsRedirect("/swagger-ui/dist/index.html"), null, "Home");

            Get("/users", _ => GetUsers(), null, "GetUsers");

            Post("/users", _ =>
            {
                var user = this.Bind<User>();
                return PostUser(user);
            });
        }

        [Route("GetUsers")]
        [Route(HttpMethod.Get, "/users")]
        [SwaggerResponse(HttpStatusCode.OK, Message = "OK", Model = typeof(IEnumerable<User>))]
        private IEnumerable<User> GetUsers()
        {
            return new[] {new User {Name = "Vincent Vega", Age = 45}};
        }

        [Route(HttpMethod.Post, "/users")]
        [SwaggerResponse(HttpStatusCode.OK, Message = "OK", Model = typeof(User))]
        [Route(Produces = new[] { "application/json" })]
        [Route(Consumes = new[] { "application/json", "application/xml" })]
        private User PostUser([RouteParam(ParameterIn.Body)] User user)
        {
            return user;
        } 
    }