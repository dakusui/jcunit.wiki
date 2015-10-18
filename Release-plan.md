# Release plan
|Version|Release item                            |Target date         |
|:-------:|:-------------------------------------|:------------------:|
|**0.6.x**|**Stable** versions                   |                    |
|  0.6.0  |Coverage report (#10)                 |Dec/2015            |
|         |Generated test suite reusability (#19)|                    |
|**0.5.x**|**Development** versions              |Continually released|

# Release history
## 0.5.4 (Oct/5/2015)
### Enhancements
* **[Issue-#9](https://github.com/dakusui/jcunit/issues/9):** Local constraints support:
* **[Issue-#12](https://github.com/dakusui/jcunit/issues/12):** Support overloading methods with the same number of arguments
* **[Issue-#13](https://github.com/dakusui/jcunit/issues/13):** Multi-threading support

###Fixed bugs
* **[Issue-#14](https://github.com/dakusui/jcunit/issues/14):** Story objects are not refreshed before each test case is executed. Due to this issue, nested FSMs might not be tested when there is more than one test method in a test class.



