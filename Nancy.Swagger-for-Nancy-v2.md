# Nancy V2
NuGet Package to use: [Nancy.Swagger 2.2.0-alpha (Not Deployed Yet)](https://www.nuget.org/packages/Nancy.Swagger/2.2.0-alpha)

Once you have included the necessary packages in your NancyFx project and configured your bootstrapper and modules, you can start creating the metadata for your routes.

## Describing Using Builders
The original way to describe your routes is to use the builder methods. 
To get started, you need to create a <ModuleName>MetadataModule that extends MetadataModule<PathItem>.
For example, if you wanted to create a metadata module for your 'HomeModule', you would do the following:
   
    public class HomeMetadataModule : MetadataModule<PathItem>
    {
        public HomeMetadataModule(ISwaggerModelCatalog modelCatalog)
        {

        }
    }

TBC