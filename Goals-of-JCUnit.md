# Test design as code
In a nutshell, the goal of **JCUnit** is "Model your application as code and let JCUnit do the rest." as stated at [the first line of the repository](https://github.com/dakusui/jcunit).

In this section, I'll walkthrough 

## Background: Pains in JUnit test codes

Following is a JUnit test code that I would write first for a certain software under test, ```Sut```.

```java

  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    // given
    DataSet dataSet = DataSetRepository.load("dataset/directory/A.dat");

    // when
    Sut sut = Sut.createSut(dataSet);
    ResultSet resultSet = sut.performQuery(QueryFactory.create("query:X=x"));

    // then
    assertThat(resultSet, ResultSetMatchers.sizeIsEqualTo(1));
  }

```

This test method looks clean so far, but the test class that encloses this method will become messier and messier as you try to improve test coverage over your SUT because you will need to keep adding similar but slightly different test methods to try with different data sets and queries. 

When we have another dataset ```B.dat```, you will add another 
```java

  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    DataSet dataSet = DataSetRepository.load("dataset/directory/A.dat"); //given
    Sut sut = Sut.createSut(dataSet);
    ResultSet resultSet = sut.performQuery(QueryFactory.create("query:X=x"));  //when
    ...
  }

  @Test 
  public void givenDataSetB$whenPerformQueryX$then...() {
    DataSet dataSet = DataSetRepository.load("dataset/directory/B.dat"); //given
    Sut sut = Sut.createSut(dataSet);
    ResultSet resultSet = sut.performQuery(QueryFactory.create("query:X=x"));  //when
    ...
  }

```

Next you will want to another set of variants of the test methods above for a query **Y**(```query:Y=y```).

```java

  @Test 
  public void givenDataSetA$whenPerformQueryY$then1entryReturned() {
    DataSet dataSet = DataSetRepository.load("dataset/directory/A.dat"); //given
    Sut sut = Sut.createSut(dataSet);
    ResultSet resultSet = sut.performQuery(QueryFactory.create("query:Y=y"));  //when
    ...
  }

  @Test 
  public void givenDataSetB$whenPerformQueryX$then...() {
    DataSet dataSet = DataSetRepository.load("dataset/directory/B.dat"); //given
    Sut sut = Sut.createSut(dataSet);
    ResultSet resultSet = sut.performQuery(QueryFactory.create("query:Y=y"));  //when
    ...
  }

```

You've already had 4 test methods, but it is not so easy to refactor them because what you would want to verify in test methods is it a good idea to extract a method ```exerciseTest``` such as following?

```java
  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    assertThat(
      exerciseTest("dataset/directory/A.dat", "query:X=x"), 
      ResultSetMatchers.sizeIsEqualTo(1)
    );    
  }

  private ResultSet exerciseTest(String dataSetName, String queryString,...) {
    DataSet dataSet = DataSetRepository.load(dataSetName); //given
    Sut sut = Sut.createSut(dataSet);
    return sut.performQuery(queryString);  //when
  }

```

But as you may already notice, since the test's expectation can be different depending on a combination of a value assigned to ```dataSet``` and the query you give to ```performQuery```, this approach wouldn't work that good. Suppose that the ```query:Y=y``` should retrieve 2 documents from dataSet ```A.dat``` but 3 from ```B.dat```. 

```java
  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    assertThat(exerciseTest("dataset/directory/A.dat", "query:X=x"), sizeIsEqualTo(1));    
  }
  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    assertThat(exerciseTest("dataset/directory/B.dat", "query:X=x"), sizeIsEqualTo(1));    
  }
  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    assertThat(exerciseTest("dataset/directory/A.dat", "query:Y=y"), sizeIsEqualTo(2));    
  }
  @Test 
  public void givenDataSetA$whenPerformQueryX$then1entryReturned() {
    assertThat(exerciseTest("dataset/directory/B.dat", "query:Y=y"), sizeIsEqualTo(3));    
  }

```
Right now, factors involved in this test are only 2, but it is quite common situation for you to have several or a dozen of (or even more) factors you want to try with. In such a situation, the number of test cases can easily explode or you need to accept a risk where you are missing important combinations in your test class.

