<img src="https://github.com/dakusui/jcunit/blob/0.5.x/src/main/resources/JCunit-logo.png" alt="jcunit" style="width;100"> is a project to provide a general purpose Java testing framework based on combinatorial testing technique.

The product should be able to test various products from a library to applications and various phases from unit testing to system testing. But product specific features and phase specific features are not in focus of it and they should be provided outside this product, e.g., Log collection mechanism, which will be useful for system testing, or adapters for web applications will not be included in this product. Please refer to [Design policy](https://github.com/dakusui/jcunit/wiki/Design-policy) for more detail. 

# Release plan
```n.{odd number}.x``` releases are development ones, where various enhancements and specification changes happen (, author tries to keep JCUnit compatible with previous stable version, though). While ```n.{even number}.x``` are stable ones, where only bug fixes will be made.

|Version|Release item                            |Target date         |
|:--------|:-------------------------------------|:-------------------|
|**0.6.x**|**Stable** versions                   |                    |
|* 0.6.0  |* [Coverage report #10](https://github.com/dakusui/jcunit/issues/10)|Dec/2015 -> Feb/2016|
|         |* [Generated test suite reusability #19](https://github.com/dakusui/jcunit/issues/19)||
|**0.5.x**|**Development** versions              |Continually released|
|* 0.5.5  |* See release history                 |Oct/25/2015(done)   |
|* 0.5.4  |* See release history                 |Oct/5/2015(done)   |

* [0.6.x release content](https://github.com/dakusui/jcunit/issues?utf8=%E2%9C%93&q=milestone%3A0.6.0+)
* [0.6.x progress](https://github.com/dakusui/jcunit/milestones/0.6.0)

# Release history
## 0.5.5 (Oct/25/2015)
In this release, the biggest change was to [separate annotation system from the other part of JCUnit](https://github.com/dakusui/jcunit/issues/23). By this change, it became easier to reuse tuple generators, create your own plugings, or even to create your own runners.
Package names of annotations and plugins are updated. Also ```init``` and ```parameterTypes``` methods of plugins are removed and plug-ins are now able to declare their parameters in constructors using ```@Param``` annotation.

To [reuse default levels](https://github.com/dakusui/jcunit/issues/22) of primitive types, JCUnit now exposes ```@FactorField.DefaultLevels``` class, which has various ```xyzLevels``` (```xyz``` can be a name of a primitive type) methods.
 
[Documents were organized](https://github.com/dakusui/jcunit/issues/21) into 3 pages.
* [```README.md```](https://github.com/dakusui/jcunit/blob/0.5.x/README.md)
* [```TIPS.md```](https://github.com/dakusui/jcunit/blob/0.5.x/src/site/markdown/TIPS.md)
* [```FSM.md```](https://github.com/dakusui/jcunit/blob/0.5.x/src/site/markdown/FSM.md)

Maven coordinate for this release is following.

```xml

    <dependency>
      <groupId>com.github.dakusui</groupId>
      <artifactId>jcunit</artifactId>
      <version>0.5.5</version>
    </dependency>
```
Note that annotations, plugins (tuple generators, constraint managers, etc), and some other classes are moved to other packages. ```DefaultLevelsProvider``` and ```MethodLevelsProvider``` are abolished.

### Enhancements
* **[Issue-#21](https://github.com/dakusui/jcunit/issues/21):** Organize documentation
* **[Issue-#22](https://github.com/dakusui/jcunit/issues/22):** Expose default values of @FactorField
* **[Issue-#23](https://github.com/dakusui/jcunit/issues/23):** Separate annotation system from the other parts of JCUnit

## 0.5.4 (Oct/5/2015)
### Enhancements
* **[Issue-#9](https://github.com/dakusui/jcunit/issues/9):** Local constraints support:
* **[Issue-#12](https://github.com/dakusui/jcunit/issues/12):** Support overloading methods with the same number of arguments
* **[Issue-#13](https://github.com/dakusui/jcunit/issues/13):** Multi-threading support

###Fixed bugs
* **[Issue-#14](https://github.com/dakusui/jcunit/issues/14):** Story objects are not refreshed before each test case is executed. Due to this issue, nested FSMs might not be tested when there is more than one test method in a test class.

# References
* [Blog](http://jcunit.hatenablog.jp/) (Japanese; 日本語)


