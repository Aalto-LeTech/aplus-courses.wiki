**participated:** Nikolas, Olli, Nikolai

**duration:** 2h

**topics:**
* architecture of the plugin: domain model and "core" model classes that are derived from the domain model (?)
* store/access various application wide objects, such as `currentlyLoadedCourse`
* comments: javadoc style on class and method levels, simple description of parameters and outputs where is feasible, commenting tests (?)
* no anonymous entities of IJ's framework - all notifications, actions, activities live in separate classes (?)
* is the standard way we have functions (?)
```java
returnType thisIsOurFunction(InputType inputType){ ... } 
``` 
* logging: 
```java
  private final Logger logger = LoggerFactory.getLogger(this.getClass()); VS.
  private final static Logger logger = LoggerFactory.getLogger(RequiredPluginsCheckerActivity.class); VS.
  private final static Logger LOGGER = LoggerFactory.getLogger(RequiredPluginsCheckerActivity.class);
```
* exception handling (and nulls): don't return `null`, `throw`! talk on [Optionals](https://github.com/Aalto-LeTech/intellij-plugin/pull/51#discussion_r368878888) (?)
* this `String` is OK (?)
```java
 PluginManagerConfigurable.shutdownOrRestartApp("Plugins required for A+ course are now installed.");
```
* class variable is quite a rare case (if we don't do Swing :stuck_out_tongue:)(?)
* Gradle's `check` before push (or even commit)(?)
* shorter (how short) methods (?)
* **use of external frameworks (IJ, Spring, Apache commons, Mockito)** (?)
* test assertions approach for test cases with multiple asserts (?)
```java
  assertEquals("A+", notification.getGroupId()); VS.
  assertEquals("the notification group is right","A+", notification.getGroupId());
```
* testing approaches (`@FunctionalInterface`) and [IJ's test framework](https://github.com/Aalto-LeTech/intellij-plugin/blob/01068703c30ca6ea3d3051663c61cc42728af3c9/src/test/java/fi/aalto/cs/intellij/utils/RequiredPluginsCheckerUtilTest.java) (?)
* singletons/initialization (incl. lazy) etc. do we use this, why, what are the existing alternatives (?)
* notification and logging (notify user about the issue and provide some ID (reference) for teachers)