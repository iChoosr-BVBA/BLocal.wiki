# Say the world Hello?
If you haven't yet seen the hello world example, which explains the very basics, please [take a look](https://github.com/BackseatDevelopers/BLocal/wiki/Hello-World). This example assumes you know how to set up your localization, which is exactly what hello world is all about!

# Hello, JsLink!
## What's JsLink?
JsLink is one of the more important things of that come with BLocal.Web. It links your javascript and css file and initializes the debugger (if debug mode is on). You will notice it being active if you start getting red squares around the things you hover over. When you press enter, a popup should appear which will give you an editor allowing you to change the text of whatever you're hovering over.

TLDR: JsLink lets you change your localized text in-site. Awesome!

## How do I set it up?
First off, we're assuming you have basic your basic localization set up. This implies that when you call @Html.Local() in your view (with parameters if you used the static example), it doesn't throw any exceptions and simply returns you a LocalizationHelper. 