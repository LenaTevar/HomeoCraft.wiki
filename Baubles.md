[Trying to summarise this post in forge](http://www.minecraftforge.net/forum/topic/60703-1121-implementation-of-an-api-baubles/)

> Baubles is an independent mod and its api is just something you can access. Since there does not seem to be a maven repository for baubles, just put the jar in a new libs/ folder in your project root and run `` gradle --refresh-dependencies``.
> It should become available as a library in your working environment. 

> So, gathering this all into one post, I put deobfCompile ``"com.github.azanor:Baubles:${baubles_version}"`` and ``maven { url 'https://jitpack.io' } ``in their respective sections of my **build.gradle**, make a **gradle.properties** file, and place ``baubles_version=7035b13`` _(which is still the latest commit)_ in it.

> You probably need to refresh your IDE project. I think the way to do this for Eclipse is by re-running the eclipse Gradle task.


***

