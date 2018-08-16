# Getting started with CTM

On this page you can find some simple examples, which should give you a quick start into CTM.  
If you want to deepen your CTM knowledge, please see our [CTM Guidebook](./CTM-Guidebook) on more configuration options. 

## Example conditions
In all given examples below we use [GitHub](https://github.com) issues to define our product requirements:  
![Requirement definition in GitHub](assets/images/ctm_examples_GHrequirement.png)
See our [CTM Guidebook](CTM-Guidebook#1-requirements) which other tools are supportted by CTM

## Code annotated requirement mapping

1. The product's source code is written in `Java`. As our developers write automated tests for each new
requirement they work on, they comment each test with [a traceability annotation](CTM-Guidebook#code-annotations), that assigns the corresponding test method with the requirement that it safeguards. 
```java
...
    /** 
     * Overwhelming complex test, which covers my
     * product requirement #1
     */
    // Trace(GitHub:doergn/sourcecodeRepo#1)
    public void testApp() {
        assertTrue(true);
    }
...
```
*Code example 1: Note the `// Trace(GitHub:doergn/sourcecodeRepo#1)` comment which assign this test to product requirement #1*

2. CTM requires a configuration file to run:
```json
{
  "bla": "bla"
}
```

## Requirement mapping file

## Using multiple source code repositories

## Using the traceability repository

## Adding traceability repository links to requirements