# Getting started with CTM

On this page you can find some simple examples, which should give you a quick start into CTM.  
If you want to deepen your CTM knowledge, please see our [CTM Guidebook](./CTM-Guidebook) on more configuration options. 

## Code annotated requirements

In this example we use GitHub issues to define our product requirements
![Requirement Definition in GitHUb](assets/images/ctm_examples_GHrequirement.png)

The product's source code is written in Java. As our developers write automated tests for each new
requirement they work on, they comment each test with [a traceability annotation](CTM-Guidebook#code-annotations), that assigns the corresponding test method with the requirement that it safeguards. 
```java
package com.mycorp;

import junit.framework.Test;
import junit.framework.TestCase;
import junit.framework.TestSuite;

/**
 * Unit test for simple App.
 */
public class AppTest extends TestCase {

    /** 
     * Create the test case
     *
     * @param testName name of the test case
     */
    public AppTest(String testName) {
        super(testName);
    }   

    /** 
     * @return the suite of tests being tested
     */
    public static Test suite() {
        return new TestSuite(AppTest.class);
    }   

    /** 
     * Overwhelming complex test, which covers my
     * product requirement #1
     */
    // Trace(GitHub:doergn/sourcecodeRepo#1)
    public void testApp() {
        assertTrue(true);
    }

}
```

## Requirement mapping file

## Using multiple source code repositories

## Using the traceability repository

## Adding traceability repository links to requirements