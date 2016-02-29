# Changes
About changes from previous versions, refer to [release notes](https://github.com/dakusui/jcunit/wiki#release-history).

# Features, tips, and examples
## FSM support feature
FSM support of JCUnit (FSM/JCUnit) is a feature that allows you to model your
software as a finite state machine, and JCUnit generates and executes a test suite
for it.
The test suite generation can be done by JCUnit's tuple generators.

This is really fun feature. Please try. Documentation is found [here](/src/site/markdown/FSM.md).


### Reusing generated test suite
Generally speaking, pairwise test suite generation is a time consuming process.
Probably a user wants to reuse a generated test suite later.

A mechanism JCUnit has for this purpose is ```Recorder``` and ```Replayer```.
An example for them is found [here](src/test/java/com/github/dakusui/jcunit/examples/recorderreplayer/ReplayerExample.java).

### Nested factors (grouping factors)
Like [PICT][2], JCUnit is able to group factors and treat them as if one factor.
An example for this feature is found [here](src/test/java/com/github/dakusui/jcunit/examples/calc/NestedFieldExample.java).

## Tips
When you learn pairwise technique, probably you get excited that "oh I can balance a
size of test cases and coverage by this! Nice! Its idea is intuitive and looks
straightforward. A test case is essentially attributes and their values. Nice!"
But when you start testing your software using the technique, you will come
across a lot of questions.

* "A test case that uses Internet Explorer on Linux platform doesn't make sense. But this test case contributes to cover Linux platform + Apache, Apache + PostgreSQL, etc, at the same time.
* "If expectations for test cases can be different depending on a test case's values, how can I define test methods?"
* etc.

Best practices for problems you encounter might be found [here](/src/site/markdown/TIPS.md).

Also how you can customize how test cases should be generated, e.g., how to configure
possible values for a certain parameter, in case you want to use non-primitive values
what you can do, etc, can be found.


# Refefences
* [1] "Pairwise Testing", A website for pairwise technique
* [2] "PICT", A most known powerful pairwise tool by microsoft, which is now open source.

[1]: http://www.pairwise.org/
[2]: https://github.com/microsoft/pict

# Copyright and license #

Copyright 2013 Hiroshi Ukai.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this work except in compliance with the License.
You may obtain a copy of the License in the LICENSE file, or at:

  [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
