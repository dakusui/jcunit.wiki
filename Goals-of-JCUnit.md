# Test design as code
In a nutshell, the goal of **JCUnit** is "Model your application as code and let JCUnit do the rest." as stated at [the first line of the repository](https://github.com/dakusui/jcunit).

# Pains in JUnit test codes

Following is a JUnit test code that I would write for a certain application.

```java

  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    // given
    DataSet dataSet = DataSetRepository.load("A");

    // when
    ResultSet resultSet = performQuery(QueryFactory.create("X"));

    // then
    assertEquals(1, resultSet.size());
  }

```
