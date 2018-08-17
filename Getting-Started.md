# Getting started with CTM

On this page you can find some simple examples, which should give you a quick start into CTM.  
If you want to deepen your CTM knowledge, please see our [CTM Guidebook](./CTM-Guidebook) on more configuration options. 

## Example conditions
 - In all given examples below we use [GitHub](https://github.com) issues to define our product requirements:  
![Requirement definition in GitHub](assets/images/ctm_examples_GHrequirement.png)
See our [CTM Guidebook](CTM-Guidebook#1-requirements) which other tools are supported by CTM

 - :exclamation: All CTM command line calls are given here as `ctm <arguments>`.  
In case you used `go get github.com/SAP/quality-continuous-traceability-monitor` to obtain your CTM instance, please use `quality-continuous-traceability-monitor <arguments>` to execute CTM.  
**Mac and Linux**: You could also create a symbolic link as `ctm` to `quality-continuous-traceability-monitor` to call CTM by it's abbreviation (`ln -s $GOPATH/bin/quality-continuous-traceability-monitor $GOPATH/bin/ctm`).

## Code annotated requirement mapping

1. The product's source code is written in `Java`. Each automated test, that safeguards a product requirement, gets a [specific comment](CTM-Guidebook#code-annotations) which assigns the test to the corresponding product requirement. 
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
    Note the `// Trace(GitHub:doergn/sourcecodeRepo#1)` comment which assign this test to product requirement #1

2. CTM requires a configuration file to run. So we create a text file called `myCTMconfig.json` with the following content:  
    ```json
    {
      "github": {
        "base_url": "https://github.com"
      },
      "workDir": "/tmp/CTM/workdir",
      "outputDir": "/tmp/CTM/reports",
      "log": {
        "level": "INFO"
      },
      "sourcecode": [{
        "local": "/home/doergn/sourcecodeRepo",
        "language": "java"
      }],
      "testReport": [{
        "type": "xunit-xml",
        "local": "/home/doergn/sourcecodeRepo/target/surefire-reports"
      }]
    }
    ```
    Note the [`sourcecode`](CTM-Guidebook#4-configuration-file) element which points to the local source code folder.    The element [testReport](CTM-Guidebook#4-configuration-file) points to the local test result report.  
Details on the other configuration elements can be found in the [CTM Guidebook](CTM-Guidebook#4-configuration-file).

3. Execute CTM with the just created config file: `ctm -c myCTMconfig.json` which should generate an output like:  
    ```
    I0817 10:20:56.924698    7759 performance.go:13] Parse java sourcecode (/home/doergn/sourcecodeRepo) took 1.029272ms
    I0817 10:20:56.924872    7759 xunit.go:127] Parsing /home/doergn/sourcecodeRepo/target/surefire-reports/TEST-com.mycorp.AppTest.xml
    I0817 10:20:56.925226    7759 performance.go:13] Scan xunit XML test reports took 372.21µs
    I0817 10:20:56.925253    7759 performance.go:13] Create Traces took 1.251µs
    I0817 10:20:56.925312    7759 performance.go:13] Create HTML and JSON reports took 51.785µs
    ```
    - According to the output, CTM started parsing the java source code in `/home/doergn/sourcecodeRepo` for  traceability annotated tests which took it `1.029272ms`  
    - Second line shows it started parsing the xunit-xml test report `/home/doergn/sourcecodeRepo/target/surefire- reports/TEST-com.mycorp.AppTest.xml` as it was obviously the only xunit-xml test result it found in the configured path `/home/doergn/sourcecodeRepo/target/surefire-reports` (see `testReport` configuration above)
    - With the collected data, CTM generated the [overall traceability report](CTM-Guidebook#7-overall-traceability-report) (`json` and `html`) and wrote it into the given `outputDir`:
        - **/tmp/CTM/reports/ctm_report_all.json**  
        ```json
        {
          "doergn/sourcecodeRepo#1": {
            "link": "https://github.com/doergn/sourcecodeRepo/issues/1",
            "test_cases": [
            {
                "test_fullname": "com.mycorp.AppTest.testApp",
                "test_name": "testApp",
                "test_class": "com.mycorp.AppTest",
                "passed": true,
                "skipped": false
             }]
          }
        }
        ```  
        - **/tmp/CTM/reports/ctm_report_all.html** 
        ![Overall traceability report](assets/images/ctm_examples_result_overall.png)

4. You could further improve the generated [overall traceability report](CTM-Guidebook#7-overall-traceability-report), by adding the GitHub repository to the `sourcecode` element:
    ```json
    {
      "github": {
        "base_url": "https://github.com"
      },
      "workDir": "/tmp/CTM/workdir",
      "outputDir": "/tmp/CTM/reports",
      "log": {
        "level": "INFO"
      },
      "sourcecode": [{
        "local": "/home/doergn/sourcecodeRepo",
        "git": {
          "organization": "doergn",
          "repository": "sourcecodeRepo",
          "branch": "master"
        },
        "language": "java"
      }],
      "testReport": [{
        "type": "xunit-xml",
        "local": "/home/doergn/sourcecodeRepo/target/surefire-reports"
      }]
    }
    ```
    Note the new `git` element under `sourecode`  
  
    The generated [overall traceability report](CTM-Guidebook#7-overall-traceability-report) will now also contain a link to the corresponding source code in the GitHub repository:   
    - **/tmp/CTM/reports/ctm_report_all.json**   
    ```json
    {
      "doergn/sourcecodeRepo#1": {
        "link": "https://github.com/doergn/sourcecodeRepo/issues/1",
        "test_cases": [
          {
            "test_fullname": "com.mycorp.AppTest.testApp",
            "test_name": "testApp",
            "test_class": "com.mycorp.AppTest",
            "test_source": "https://github.com/doergn/sourcecodeRepo/blob/master/src/test/java/com/mycorp/AppTest.java",
            "passed": true,
            "skipped": false
          }]
        }
    }
    ```  
    Note the new `test_source` element  
    - **/tmp/CTM/reports/ctm_report_all.html** 
    ![Overall traceability report with source code link](assets/images/ctm_examples_result_overall_link.png)
    Note the new link at the source code

## Requirement mapping file

What if the product's source code is not written in any of the [supported languages](CTM-Guidebook#code-annotations)? Also some teams don't want/can't add comments to their automated tests. In this case you can pass a [requirement mapping file](CTM-Guidebook#requirement-mapping-file) to CTM. The [requirement mapping file](CTM-Guidebook#requirement-mapping-file) is a `json` file which maintains the relations between product requirement and automated test.

1. Let's create a [requirement mapping file](CTM-Guidebook#requirement-mapping-file) and save it as `r_mapping.json`. The content of the file would be:
    ```json
    [
      {
        "source_reference": "com.mycorp.AppTest.testApp()",
        "github_keys": [
          "doergn/sourcecodeRepo#1"
        ]
      }
    ]
    ```
    Note the brackets `()` after `com.mycorp.AppTest.testApp` which indicates `testApp` is a method/function.

2. The corresponding CTM configuration file (which we save as `myCTMconfig.json`) will have the following content:  
    ```json
    {
      "github": {
          "base_url": "https://github.com"
      },
      "workDir": "/tmp/CTM/workdir",
      "outputDir": "/tmp/CTM/reports",
      "log": {
          "level": "INFO"
      },
      "mapping": {
          "local": "/tmp/CTM/r_mapping.json"
      },
      "testReport": [{
          "type": "xunit-xml",
          "local": "/home/doergn/sourcecodeRepo/target/surefire-reports"
       }]
    }
    ```
    Note the [`mapping`](CTM-Guidebook#4-configuration-file) element, which replaces the `sourcecode` element from example [Code annotated requirement mapping](#code-annotated-requirement-mapping). 

3. Execute CTM with the config file: `ctm -c myCTMconfig.json` which should generate an output like:  
    ```
    I0817 14:25:19.260275   10311 performance.go:13] Read mapping file took 38.735µs
    I0817 14:25:19.260465   10311 xunit.go:127] Parsing /home/dirk/git/sourcecodeRepo/target/surefire-reports/TEST-    com.mycorp.AppTest.xml
    I0817 14:25:19.260947   10311 performance.go:13] Scan xunit XML test reports took 509.375µs
    I0817 14:25:19.260974   10311 performance.go:13] Create Traces took 1.688µs
    I0817 14:25:19.261068   10311 performance.go:13] Create HTML and JSON reports took 87.454µs
    ```
    - As no source code needs to be parsed (the mapping between product requirement and automated test is now in the `r_mapping.json` file), CTM started right away with parsing the xunit-xml test report `/home/doergn/sourcecodeRepo/target/surefire-reports/TEST-com.mycorp.AppTest.xml`
    - The last two log entries `Create Traces` and `Create HTML and JSON reports` indicate CTM wrote the [overall traceability report](https://github.com/SAP/quality-continuous-traceability-monitor/wiki/CTM-Guidebook#7-overall-traceability-report) (`json` and `html`) into the given `outputDir`:
        - **/tmp/CTM/reports/ctm_report_all.json**  
        ```json
        {
          "doergn/sourcecodeRepo#1": {
            "link": "https://github.com/doergn/sourcecodeRepo/issues/1",
            "test_cases": [
            {
                "test_fullname": "com.mycorp.AppTest.testApp",
                "test_name": "testApp",
                "test_class": "com.mycorp.AppTest",
                "passed": true,
                "skipped": false
             }]
          }
        }
        ```  
        - **/tmp/CTM/reports/ctm_report_all.html**  
        ![Requirement definition in GitHub](assets/images/ctm_examples_result_overall.png)

4. You could further improve the generated [overall traceability report](CTM-Guidebook#7-overall-traceability-report), by adding the source code location to the [requirement mapping file](CTM-Guidebook#requirement-mapping-file):
    ```json
    [
      {
        "source_reference": "com.mycorp.AppTest.testApp()",
        "filelocation": {
          "git": {
            "organization": "doergn",
            "repository": "sourcecodeRepo",
            "branch": "master"
          },
          "relativePath": "./src/test/java/com/mycorp/AppTest.java"
        },
        "github_keys": [
          "doergn/sourcecodeRepo#1"
        ]
      }
    ]
    ```
    Note the new `filelocation` element. `git` contains the GitHub repository coordinates while `relativePath` contains the relative location of the automated test source code inside the GitHub repository.  
  
    The generated [overall traceability report](CTM-Guidebook#7-overall-traceability-report) will now also contain a link to the corresponding source code in the GitHub repository:   
    - **/tmp/CTM/reports/ctm_report_all.json**   
    ```json
    {
      "doergn/sourcecodeRepo#1": {
        "link": "https://github.com/doergn/sourcecodeRepo/issues/1",
        "test_cases": [
          {
            "test_fullname": "com.mycorp.AppTest.testApp",
            "test_name": "testApp",
            "test_class": "com.mycorp.AppTest",
            "test_source": "https://github.com/doergn/sourcecodeRepo/blob/master/src/test/java/com/mycorp/AppTest.java",
            "passed": true,
            "skipped": false
          }]
        }
    }
    ```  
    Note the new `test_source` element  
    - **/tmp/CTM/reports/ctm_report_all.html** 
    ![Overall traceability report with source code link](assets/images/ctm_examples_result_overall_link.png)
    Note the new link at the source code


## Using multiple source code repositories

## Using the traceability repository

## Adding traceability repository links to requirements

## Using CTM to document a certain release