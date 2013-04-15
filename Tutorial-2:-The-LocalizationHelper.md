Before using this tutorial, please look at:
* [Introduction: Hello World](https://github.com/BackseatDevelopers/BLocal/wiki/Hello-World)
* [Tutorial 1: Hello JsLink](https://github.com/BackseatDevelopers/BLocal/wiki/Tutorial-1:-Hello-JsLink)

## What is the Localization Helper?
The localization Helper is the thing you get back when you call @Html.Local(). It replaces the HtmlHelper (@Html) and allows you to build tags which use both localized and non-localized values. It allows you to very easily localize attributes and has some very handy methods.

## Keep it simple
Here's a short comparison of some vanilla localization to show that we don't make localization more complicated than already it is.

Standard .NET:
```
@Imports AppName.My.HomeIndexResources
<p>@Messages.LocalizedParagraph</p>
or
<p><%$ Resources:HomeIndexResources, LocalizedParagraph %></p>
```
LocalizationHelper (BLocal)
```
@local.Paragraph("localizedparagraph")
or
@local.Tag("p", "localizedparagraph")
```
##

Although Razor's HtmlHelper was a HUGE step in the good direction, I still wasn't quite happy about it. When I did a rewrite of it with the LocalizationHelper, I decided to make some additional changes. Here is a simple demonstration:

Standard .NET (more complex example)
```

        @using (Html.BeginForm("Index", "Home", FormMethod.Post, new {id = "form", title = @Messages.FormTitle, @class = "myform " + formActive ? "active" : "", data_name="Sam"})) {
            
        }
```
LocalizationHelper (more complex example)
```
        @using (local.BeginForm("Index", "Home", null, FormMethod.Post).Id("form").AttrKey("title", "formtitle").Class("myform").ClassIf(formActive, "active").Data("name", "Sam").Open()) {
            
        }
```

As you can see, both take up about the same space, but the second example is more fun to type, easier to read and less prone to error.