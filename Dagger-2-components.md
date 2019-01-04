# Dagger 2 components
I am using [dagger2](https://google.github.io/dagger/) to manage dependencies in this project
## Singleton management
The way I manage *singletons* in this project is the following.
I have extended the [Application] class with a companion object that holds a reference to the FusyApplication instance, and builds the [FictionComponent] on the *onCreate()* call.
I have create an [Injector] class that gets the [FictionComponent] from the [FusyApplication] and returns it to the *activity/fragment*.
***
![FictionDependencies](images/SingletonInjection.png)
<br />
[Edit diagram](https://www.draw.io/#HCamilleBC%2Ffusy%2Fmaster%2Fdocs%2Fimages%2FSingletonInjection.xml)
## Fiction Component
I am using dagger to try my hand at dependency injection. I've decided to create a singleton component that will manage the [FictionRepository], which itself will manage the *Fiction Db* and the *Fiction hosts* (i.e. RoyalRoad, FanFiction...).
### Diagram
***
![FictionDependencies](images/FictionDependencies.png)
<br />
[Edit diagram](https://www.draw.io/#HCamilleBC%2Ffusy%2Fmaster%2Fdocs%2Fimages%2FFictionDependencies.xml)