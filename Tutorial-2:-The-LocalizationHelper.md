Before using this tutorial, please look at:
* [Introduction: Hello World](https://github.com/BackseatDevelopers/BLocal/wiki/Hello-World)
* [Tutorial 1: Hello JsLink](https://github.com/BackseatDevelopers/BLocal/wiki/Tutorial-1:-Hello-JsLink)

## What is the Localization Helper?
The localization Helper is the thing you get back when you call @Html.Local(). It replaces the HtmlHelper (@Html) and allows you to build tags which use both localized and non-localized values. It allows you to very easily localize attributes and has some very handy methods.

## Syntactic sugar
Although Razor's HtmlHelper was a HUGE step in the good direction, I still wasn't quite happy about it. When I did a rewrite of it with the LocalizationHelper, I decided to make some additional changes. Here are some examples of normal MVC versus our new helper .

Standard .NET:
```
@Imports AppName.My.Resources
<p>@Messages.Foo</p>
or
<p><%$ Resources:WebResources, LocalizedParagraph %></p>
```
LocalizationHelper (BLocal)
```
@local.Paragraph("localizedparagraph")
or
@local.Tag("p", "localizedparagraph")
```