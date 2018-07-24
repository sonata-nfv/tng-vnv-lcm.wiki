

`WIP needs a breakdown of what is in test descriptor/config.cfg and why`

All test packages follow the form described in the overall [5GTANGO package specification](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST). In order to create a test package for the V4.0 release the following files are required

#### Test Descriptor 

 (**package location:** Definitions/test-descriptor.yml)

The [Test Descriptor](https://github.com/sonata-nfv/tng-schema/wiki/overview) is required to define the type and configuration parameters of a test. An example of the structure of a test descriptor is given [here](https://github.com/sonata-nfv/tng-schema/blob/master/test-descriptor/examples/test-descriptor-example.yml)

#### runner.sh

 (**package location:** Tests/runner.sh)

runner.sh is the current mechanism used to execute the test component. An example runner.sh is given [here](https://github.com/sonata-nfv/tng-y1-demo/blob/master/tests/http-benchmark-test/Tests/runner.sh)

#### config.cfg

 (**package location:** Tests/config.cfg)

config.cfg is the current mechanism to input test specific parameters for use by the runner.sh test execution script. An example config.cfg is given [here](https://github.com/sonata-nfv/tng-y1-demo/blob/master/tests/http-benchmark-test/Tests/config.cfg)