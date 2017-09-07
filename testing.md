# Testing

Three different categories of tests are used: unit tests, scenario tests,
and live scenario tests.

In most cases, only unit tests are required to validate changes. For large
changes, functional or integration tests are often needed. In these cases,
live scenario tests can be used to test end to end scenarios.

## Unit tests

To run these tests, from the root of the repo run the following script:

```bash
./scripts/verify.sh local
```

This command also runs PyLint to check code style.

Unit tests should never depend on external connections or local resources such
as file I/O. Be mindful of how long a unit test runs. Unit tests should
never run for longer than a few seconds.

## Scenario tests

Scenario tests are designed to be repeatable functional tests. These tests
take advantage of recording thanks to `vcrpy` in the `knack` CLI framework.

For examples of these tests, take a look at `scenario_test.py` in the `tests`
module.

These tests can be run from recordings, or against live Azure Service Fabric
clusters. By default these tests are disabled. To run these more intensive
tests, environment variables must specify a Service Fabric cluster endpoint
to connect to. The expected variable name is as follows:

```bash
EXPORT SF_TEST_ENDPOINT=http://test.azure.com:19080
```

Here, the endpoint should be the HTTP gateway URI of a Service Fabric cluster.

## Live scenario tests

For more complicated scenarios that cannot run in automation, use a live
scenario test. Run live scenario tests to validate complex workflows such as
application life cycle or cluster upgrade.

The follow sections document each live scenario test.

### Application life cycle (`application_lifecycle_test`)

Basic application life cycle test, excluding application upgrade.
Note, this test may result in altered Service Fabric cluster state, be sure
to clean up any state if the test fails before subsequent runs.

#### Enable

Enable this test by specifying a path to a Service Fabric application package:

```bash
EXPORT SF_TEST_APP_PATH=/Users/test/Downloads/sample_apps/CalcApp/
```