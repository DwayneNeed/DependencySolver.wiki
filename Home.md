# Motivating Scenario
I need to write test automation for end-to-end scenarios using the IaaS offerings from a cloud provider.  This includes creating compute, networking, and storage primitives and testing the various APIs.  A test might be only interested in a simple operation, say adding a data disk, but before you can invoke that API you need a VM, and to get a VM you need some networking and storage primitives.  The test quickly becomes complicated and lengthy (both in terms of code and time to execute).  The more the test must do to setup before (and cleanup after) its central action, the more chance there is for something to go wrong causing the test to fail, and likely attributing the failure to the wrong thing.

What I would like is a way to write a test that just focuses on its central action, and expresses the requirements for the inputs it consumes as well as the guarantees about the outputs it produces.  Other tests can provide outputs that are suitable to pass as inputs to this test.  A sufficiently advanced test runner can orchestrate a sequence of tests cases, passing the resources between them, in order to achieve a test pass that efficiently exercises each test at least once.

It seems obvious that the infrastructure for this system would be useful in a number of other contexts, and so I started this project.

```mermaid
graph TD
A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```