**participated:** Nikolas, Olli, Nikolai

**duration:** 2h

**topics:**
* architecture of the plugin: domain model and "core" model classes that are derived from the domain model (?)
* store/access various application wide objects, such as `currentlyLoadedCourse`

**domain model: [schema 1](https://photos.app.goo.gl/3C28EDuRgarDRvgB8) and [schema 2](https://photos.app.goo.gl/YREWrp9AGV6GcigH6)**
* comments: javadoc style on class and method levels, simple description of parameters and outputs where is feasible, commenting tests (?)

**AHHA, we do so**
* no anonymous entities of IJ's framework - all notifications, actions, activities live in separate classes (?)

**AGREED**
* is the standard way we have functions (?)
```java
returnType thisIsOurFunction(InputType inputType){ ... } 
``` 

**AGREED**
* logging: 
```java
  private final Logger logger = LoggerFactory.getLogger(this.getClass()); VS.
  private final static Logger logger = LoggerFactory.getLogger(RequiredPluginsCheckerActivity.class); VS.
  private final static Logger LOGGER = LoggerFactory.getLogger(RequiredPluginsCheckerActivity.class);
```
**private final static Logger logger = LoggerFactory.getLogger(RequiredPluginsCheckerActivity.class);**

**logger.error only for bugs, not invalid user data**
* exception handling (and nulls): don't return `null`, `throw`! talk on [Optionals](https://github.com/Aalto-LeTech/intellij-plugin/pull/51#discussion_r368878888) (?)

**decided to go with throwing approach (JDKs and custome exceptions), handling occurs where the developer feels feasible**
* this `String` is OK (?)
```java
 PluginManagerConfigurable.shutdownOrRestartApp("Plugins required for A+ course are now installed.");
```
**it's OK**

* class variable is quite a rare case (if we don't do Swing :stuck_out_tongue:)(?)

**it's OK**
* Gradle's `check` before push (or even commit)(?)

**YES, before commit**
* shorter (how short) methods (?)
* use of external frameworks (IJ, Spring, Apache Commons, Mockito) (?)

**YES, we try**
* test assertions approach for test cases with multiple asserts (?)
```java
  assertEquals("A+", notification.getGroupId()); VS.
  assertEquals("the notification group is right","A+", notification.getGroupId());
```
**YES, trying the additional messages for asserts**
* testing approaches (`@FunctionalInterface`) and [IJ's test framework](https://github.com/Aalto-LeTech/intellij-plugin/blob/01068703c30ca6ea3d3051663c61cc42728af3c9/src/test/java/fi/aalto/cs/intellij/utils/RequiredPluginsCheckerUtilTest.java) (?)

**two types of tests for now:**
* **unit tests blablablaTest.javalogger.error only for bugs, not invalid user data**
* **"framework" test blablablaFTest.java (kinda integration tests, where testing the integration with IJ platform**

* singletons/initialization (incl. lazy) etc. do we use this, why, what are the existing alternatives (?)

**only for special cases, say domain model objects access**
* notification and logging (notify user about the issue and provide some ID (reference) for teachers)