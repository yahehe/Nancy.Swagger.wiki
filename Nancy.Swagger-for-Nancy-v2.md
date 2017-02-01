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

Note: ISwaggerModelCatalog and ISwaggerTagCatalog are already registered with Nancy by Nancy.Swagger to be used for dependency injection, so you don't need to worry about instantiating them.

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