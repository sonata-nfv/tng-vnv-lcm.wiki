

All test packages follow the form described in the overall [5GTANGO package specification](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST). In order to create a test package for the V4.0 release the following files are required

#### Test Descriptor 

 (**package location:** Definitions/test-descriptor.yml)

The [Test Descriptor](https://github.com/sonata-nfv/tng-schema/wiki/overview) is required to define the type and configuration parameters of a test. An example of the structure of a test descriptor is given [here](https://github.com/sonata-nfv/tng-schema/blob/master/test-descriptor/examples/test-descriptor-example.yml)

The  following is a brief description of the relevant fields used.

| key                           | role                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| descriptor_schema             | http link to correct schema to use                           |
| name                          | name of the test descriptor                                  |
| version                       | version number                                               |
| author                        | author of the test descriptor                                |
| description                   | detailed description of the role of the test                 |
| test_type                     | type of test (currently TTCN3/BASH/WRK) |
| test_execution_files          | location of any associated binaries to be delivered to test plugin |
| test_configuration_parameters | sequence of parameters can be unique to test_type and depends on implementation input requirements of test plugin |
| parameter_name               | name of parameter                                            |
| parameter_definition         | descriptive role of parameter                                |
| parameter_value              | value for parameter                                          |
| content_type                 | indication of type of content of value (MIME type)           |
| Test_category                 | Section for the categorization of the test (for future )     |
| category_type                | Test broad category type (for future)                        |
| test_execution                | Test execution parameters & tags                             |
| test_tag                     | tag to group test allocations                                |
| tag_id                       | tag id for identification                                    |


#### runner.sh

 (**package location:** Tests/runner.sh)

runner.sh is the current mechanism used to execute the test component. An example runner.sh is given [here](https://github.com/sonata-nfv/tng-y1-demo/blob/master/tests/http-benchmark-test/Tests/runner.sh)

#### config.cfg

 (**package location:** Tests/config.cfg)

config.cfg is the current mechanism to input test specific parameters for use by the runner.sh test execution script. An example config.cfg is given [here](https://github.com/sonata-nfv/tng-y1-demo/blob/master/tests/http-benchmark-test/Tests/config.cfg)