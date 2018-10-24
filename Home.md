This gradle plugin will support the following features 

Build
------
1. Compile solidity contract source. Using solc on supported Ubuntu OS, otherwise through docker container.
2. If the project structure follows the supported convention, developer doesn't need to  configure the source or output folder in the gradle build file.
The default convention is similar to maven / gradle based java project with the following folder structure for solidity projects.
    ```
    - project
        - src/main/solidity
        - src/test
    ```
3. Developer should have an option to manually configure sourceSets for any other project structure.
 
Deploy & Test
--
The plugin will be extended for contract deployment support.

1. The contract deployment on remote AION node (test) should be supported through a deploy task.

2. Explore the possibility of starting an embedded or trimmed down version of AION node which can only provide a smart contract execution environment during development. This will help developers to test their smart contract during development without making an actual deployment. The feasibility of this option needs to be discussed with AION team.

3. If #2 is possible, provide the support to start a lite version of AION node (or embedded node) through gradle. Through deploy task, developer can deploy the contract to the embedded/local AION node and run the test cases.

4. Developer should be able to run the unit tests for the contracts if an embedded contract execution environment is possible.
          
