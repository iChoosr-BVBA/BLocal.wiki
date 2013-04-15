## NuGet
You can get [get this project on NuGet](https://nuget.org/packages/BLocal.Web). This will add the required assembly references as well as two other files (jquery.localization.js, jquery.localization.css), which will be covered in a second tutorial.

## Assembly References to add to your project
* BLocal (.dll)
* BLocal.Web (.dll)
 
## Your basic setup (Global.asax, Application_Start)
```
// configure required providers using out-of-the-box implementations
// this will create the localization.xml file in the root of your web application
// if your app does not have write access here, this will fail
var localizationFilePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "localzization.xml");
var valueProvider = new XmlValueProvider(localizationFilePath, true);
var notifier = new ExceptionNotifier();
var localeProvider = new MvcLocaleProvider("en", "nl");
var partProvider = new MvcPartProvider(new Part("General"));
var logger = new VoidLogger();
```

## Setting it up with IoC (example uses NInject)
```
kernel.Bind<ILocalizedValueProvider>().ToConstant(valueProvider).InSingletonScope();
kernel.Bind<INotifier>().ToConstant(notifier).InSingletonScope();
kernel.Bind<ILocaleProvider>().ToConstant(localeProvider).InSingletonScope();
kernel.Bind<IPartProvider>().ToConstant(partProvider).InSingletonScope();
kernel.Bind<ILocalizationLogger>().ToConstant(logger).InSingletonScope();

// set up the repository and context, this is actually our goal here!
kernel.Bind<LocalizationRepository>().ToSelf().InRequestScope();
kernel.Bind<ILocalizationContext>().To<AlwaysDebuggingContext>().InRequestScope();
```

## Setting it up statically (not recommended)
```
// create static class with Repository property
public static class LocalizationContainer
{
	public static LocalizationRepository Repository { get; set; }
}
```
```
// counterpart in global.asax (assumes you already configured the required providers just before this
LocalizationContainer.Repository = new LocalizationRepository(valueProvider, notifier, localeProvider, partProvider, logger);
```
## Getting a hold of the localization inside your view (demonstrated with Razor)
Don't forget the @using statement at the top (or you can set it up in your web.config if you prefer)
```
@using BLocal.Web
@{
    Layout = null;
    // you can only use this if you went with the IoC approach earlier
    var local = @Html.Local();
    // this one can be used if you went with the static approach earlier
    var local = @Html.Local(LocalizationContainer.Repository, true);
}
<!DOCTYPE html>
<html>
    <head>
        <title>My First BLocal</title>
    </head>
    <body>
        <div>
            <!-- simple paragraph -->
            @local.Paragraph("helloworld")
        </div>
        <!-- similar to razors @Html.BeginForm(), but localized -->
        @using (local.BeginTag("div").AttrKey("title", "testattributes").Open()){
            <!-- demonstration of jquery-inspired attribute chaining on your localized (and non-localized) tags -->
            @local.Anchor("gotomain", "https://github.com/Soflar/BLocal").ClassIf(bLocalIsAwesome, "yes it is").Attr("target", "_blank")
        }
    </body>
</html>
```

#There's more!

If you'd like to explore the more awesome features of our localization system, check out [Tutorial 1: Hello JsLink](https://github.com/BackseatDevelopers/BLocal/wiki/Tutorial-1:-Hello-JsLink)

#Demo available

Can't get the example to work? See if you can figure it out by downloading [our demo app](https://github.com/BackseatDevelopers/BLocal/tree/master/BLocal.Web.Demo) which has the basic setup.