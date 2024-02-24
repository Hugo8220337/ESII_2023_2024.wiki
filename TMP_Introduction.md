
- The following document is a guide and will be used to outline the approach Group 22 will be having towards testing, testing strategies, and the amount of resources dedicated to this vital part of the project.
 
- The TMP will be laying down strategies for the Test Driven Development approach that the group has been entrusted with following for this project; the tests should go over the largest possible coverage when doing black box tests to each component of the project since we will not  be carrying out white box test as these would be far too tasking and resource demanding with the timeline we have available. 

- Our objective with following a TDD approach is to ensure that while the program achieves a good level of security, reliability, performance, the testing part of the project isn't left abandoned and done half assedly by the end of each sprint. 

- Some of the risks we must admit with following a black box testing only approach is that we will be restrained in our ability of testing code; since black box tests only focus on external behaviors of our program without looking at it's contents, it might lead to inadequate code path coverage in some instances, running the potential risk of missing important vulnerabilities hidden in the interior of the code. We hope to somewhat mitigate this problem by doing the tests before the code, so that we may keep what tests we have in mind prior to coding, and that will hopefully cause each team member to code with their tests in mind. 

- Another risks involve a reduced ability to solve complex bugs that may be hidden in the details of our code since, again, black box tests might fail to have adequate code path coverage. We also fall into the risk of redundancy since without white box testing, there might be a number of overlapping test scenarios within black box tests  when one hopes to create higher code path coverage. Lastly a **big risk** might be the one of having little tests due to having done a subpar job when it comes to laying down our requirements and design prior to doing the tests and code since black box tests heavily rely on documentation and design to achieve somewhat adequate coverage. 

Sources : 

- IEEE Press, Test Plan Template (IEEE 829-1998 Format). <Available at: <https://www.ecs.csun.edu/~rlingard/comp480/TestPlanTemplate.pdf >