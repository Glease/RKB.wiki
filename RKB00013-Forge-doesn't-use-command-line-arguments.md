# Used command line arguments

Well in fact forge **doesn't use any** command line args. If its doc (or someone else) does say it uses some command line args, it means *system properties specified at command line*.

***
### Difference between command line arguments and system properties specified at command line
Let's take this command as an example:

    java -Xmx64m -Dfoo.bar=blitz -jar echo.jar Hello world!

Well with enough programming experience you can infer what it does. Just a hello world.

In this command,

`-Xmx64m` is a *JVM flag*, which is not visible from a application's view (unless you use `javax.management.*`). It specifies the max heap size is 64 megabytes, which *should* be enough for a simple echo program.

`-Dfoo.bar=blitz` is a system property. It can be retrieved through `System.getProperty()`. If it's boolean, long or integer, it can also be retreived through `Integer.getInteger()`, `Long.getLong()` or `Boolean.getBoolean()` [(another nonsense of early Java design)](https://www.google.com/search?q=YourLanguageSucks+java&ie=utf-8&oe=utf-8). In this example you can retrieve its value through `System.getProperty("foo.bar")`, which will yield `"blitz"`

`Hello world` are command line arguments, which will be parsed into `{"Hello", "world"}` and passed to your `main` method. Forge mods can see this only through `ITweaker.getLaunchArguments()`, and normally, if not in any cases, you don't need this. 
***

Public domain. This doesn't worth copyrighting.