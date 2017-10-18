![JCUnit](https://github.com/dakusui/jcunit/blob/0.5.x/src/main/resources/JCunit-logo.png) is a framework to perform combinatorial tests using 'pairwise'(or more generally 't-wise')
technique.
About what combinatorial testings are, articles below are useful as a starting point.

* [Pairwise Testing][1]
* [All-pairs testing](http://en.wikipedia.org/wiki/All-pairs_testing)
* [Introduction to Combinatorial Testing](http://mse.isri.cmu.edu/software-engineering/documents/faculty-publications/miranda/kuhnintroductioncombinatorialtesting.pdf)
* [Automated Combinatorial Testing for Software (ACTS)][3]

Very roughly to say, it's a technique to generate test cases with good 'coverage'
without making the number of test cases explode.

Suppose that we have a software product that can be run on various platforms, under
various application/web servers, with various DBMSs, etc. Probably, we can describe
this situation as following.

|Factor            |Levels                                   |
|:----------------:|:----------------------------------------|
|Platform          |Linux, MacOSX, Windows                   |
|Java              |JavaSE7, JavaSE8, OpenJDK7               |
|Browser           |Safari, Firefox, Chrome, InternetExplorer|
|DBMS              |PostgreSQL, MySQL, SQLServer             |
|Application server|Jetty, Tomcat                            |
|Web server        |Apache HTTP server, IIS                  |

In total 3 * 3 * 4 * 3 * 2 * 2 = 432 test cases will be necessary to cover all the
possible patterns.
In this example, we only have 6 paramters (factors) in this domain, fortunately.
But in real life, engineers don't get surprised even if there are more than one
hundred parameters in a system. In other words, the number of all the possible
patterns explodes very quickly.

But if we give up to cover all the possible patterns, but try to cover all the possible
value pairs, things might be a bit different.
That is, if we ensure to cover "Linux + Jetty", "Jetty + Java SE8", etc (all the value pairs),
 but we do not try to cover "Linux + Jetty + Java SE8", we can reduce the size of
 test suite dramatically.

If you run this example,

* [ConfigExample](https://github.com/dakusui/jcunit/blob/0.8.x-develop/src/test/java/com/github/dakusui/jcunit8/examples/config/ConfigExample.java)

you will notice that only 14 test cases can cover all possible value pairs.
14 vs 432 sounds impressive, doesn't it?

# Refefences
* [1] "Pairwise Testing", A website for pairwise technique
* [2] "PICT", A most known powerful pairwise tool by microsoft, which is now open source
* [3] "Automated Combinatorial Testing for Software (ACTS)", NIST Computer Security Division

[1]: http://www.pairwise.org/
[2]: https://github.com/microsoft/pict
[3]: http://csrc.nist.gov/groups/SNS/acts/index.html
