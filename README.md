# HyperExecute Assignment Submission

This repository contains my completed HyperExecute assignment covering four tasks.

---

# Task 1: HyperExecute Autosplit Test Execution

## Objective

Configured and executed the TestNG Selenium sample project on HyperExecute using Windows 11, autosplit, and concurrency.

## Configuration

- Platform: Windows 11
- Runtime: Java 11
- Autosplit: Enabled
- Concurrency: 4
- Maven dependency resolution: Enabled
- Retry on failure: Enabled

## YAML

```yaml
version: 0.1
runson: win11

autosplit: true
concurrency: 4

runtime:
  language: java
  version: 11

cacheKey: '{{ checksum "pom.xml" }}'
cacheDirectories:
  - .m2

pre:
  - mvn dependency:resolve

testDiscovery:
  type: raw
  mode: remote
  command: grep 'test name' xml/testng_win11.xml | awk '{print$2}' | sed 's/name=//g' | sed 's/\x3e//g'

testRunnerCommand: mvn test -Dplatname=win11 -DselectedTests=$test

retryOnFailure: true
maxRetries: 1

jobLabel: [selenium-testng, win11, v1, autosplit]
```

## Result

The HyperExecute job completed successfully.

- Discovery: 100% passed
- Pre steps: 100% passed
- Test execution: 100% passed
- Failed tasks: 0

## Evidence

Successful Task 1 Job:

https://hyperexecute.lambdatest.com/hyperexecute/task?jobId=30f56817-3b71-490c-a36e-698e8d1ddd4b

---

# Task 2: Environment Variables

## Objective

Defined a custom environment variable in the HyperExecute YAML and accessed the same variable from both the pre-step and Java test case.

## YAML

```yaml
env:
  ENVIRONMENT: staging

pre:
  - mvn dependency:resolve
  - echo ENVIRONMENT=%ENVIRONMENT%
```

## Java Test Code

In `src/test/java/Test1.java`:

```java
String environment = System.getenv("ENVIRONMENT");
System.out.println("ENVIRONMENT from test: " + environment);
```

## Pre-Step Evidence

```text
******************* echo ENVIRONMENT=%ENVIRONMENT% *******************
ENVIRONMENT=staging
```

## Test Execution Evidence

```text
ENVIRONMENT from test: staging
```

This confirms that the same environment variable was available during both the HyperExecute pre-step and Java test execution.

---

# Task 3: Force a Failure and Configure Retries

## Objective

Added an intentional hard assertion failure and configured HyperExecute to retry the failed test automatically.

## Intentional Failure

In `src/test/java/Test1.java`:

```java
org.testng.Assert.fail(
    "Intentional failure for Task 3 - retry demonstration"
);
```

This is a deterministic failure and is not random or flaky.

## Retry Configuration

In `hyperexecute_task1.yaml`:

```yaml
retryOnFailure: true
maxRetries: 1
```

## Evidence of Retry

HyperExecute displayed:

```text
x [2]  "Test_1" (1m6s)
x [2]  {retry 1} "Test_1" (53s)
```

The `{retry 1}` entry confirms that HyperExecute automatically retried the failed test.

## Task 3 Job Evidence

HyperExecute Job:

https://hyperexecute.lambdatest.com/hyperexecute/task?jobId=abe2d534-c922-4ad5-9e26-408c671100a1

## Final Result

The test failed again because the failure was intentionally hard-coded:

```text
FAILED

Pass test stage percentage: 75.00%
Failed test stage percentage: 25.00%
Failed Tasks: 1
```

This is expected for this task. The important requirement was to demonstrate that the retry actually happened.

---

# Task 4: Linux/Unix Basics

A sample file named `sample.log` was created for the command-line exercises.

## Sample Input

```text
INFO Test_1 PASSED
ERROR Test_2 FAILED
INFO Test_3 PASSED
FAIL Test_4 FAILED
ERROR Test_5 FAILED
```

## 1. grep

### Command

```bash
grep -E 'FAIL|ERROR' sample.log
```

### Explanation

Finds all lines containing either `FAIL` or `ERROR`.

### Output

```text
ERROR Test_2 FAILED
FAIL Test_4 FAILED
ERROR Test_5 FAILED
```

---

## 2. awk

### Command

```bash
awk '{print $2}' sample.log
```

### Explanation

Extracts and prints the second space-delimited column from every line.

### Output

```text
Test_1
Test_2
Test_3
Test_4
Test_5
```

---

## 3. sed

### Input

```text
Environment is staging
```

### Command

```bash
sed -i 's/staging/production/g' environment.txt
```

### Explanation

Replaces every occurrence of `staging` with `production`.

### Output

```text
Environment is production
```

---

## 4. Pipe: grep + awk

### Command

```bash
grep -E 'FAIL|ERROR' sample.log | awk '{print $2}'
```

### Explanation

First filters the log for `FAIL` or `ERROR`, then extracts the second column from the matching lines.

### Output

```text
Test_2
Test_4
Test_5
```

---

# Files Included

| File | Purpose |
|---|---|
| `hyperexecute_task1.yaml` | HyperExecute configuration |
| `src/test/java/Test1.java` | Environment variable access and intentional failure |
| `xml/testng_win11.xml` | TestNG configuration |
| `sample.log` | Sample log for Task 4 |
| `environment.txt` | sed find-and-replace example |
| `assignment.txt` | Assignment reference |
| `README.md` | Assignment documentation |

---

# Key HyperExecute Concepts Demonstrated

## Autosplit

Autosplit distributes discovered tests across multiple execution tasks for parallel execution.

## Concurrency

```yaml
concurrency: 4
```

Allows multiple execution tasks to run concurrently.

## Environment Variables

The YAML variable can be accessed from Java using:

```java
System.getenv("ENVIRONMENT");
```

## Retry

```yaml
retryOnFailure: true
maxRetries: 1
```

Automatically retries a failed test once.

## Test Discovery

The discovery command identifies the TestNG tests before execution.

## Logs

HyperExecute logs were used to verify successful execution, environment-variable output, intentional failure, and retry behavior.

---

# Conclusion

All four assignment tasks were implemented and demonstrated.

- Task 1 demonstrates HyperExecute autosplit and parallel execution.
- Task 2 demonstrates environment-variable propagation from YAML to Java.
- Task 3 demonstrates automatic retry using a deterministic failure.
- Task 4 demonstrates practical `grep`, `awk`, `sed`, and pipe usage.