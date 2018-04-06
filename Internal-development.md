This page is for Service Fabric internal developers who are adding commands that take dependency on a not yet released version of the python SDK.

## Setting Target to Unreleased Python SDK

### Setting target on local machine

The easiest way to set up for internal development work is to complete the regular [[setup steps|Developer-setup]]. After following those steps, swap out
the downloaded Python SDK with one containing the changes you want to test against.
To swap:

1. Build the version of Swagger containing the changes you want.
2. Copy the Python SDK generated into the environment folder of your virtual environment.

The generated Python SDK from Swagger can be found in the `out` folder. It should be at 
`out\debug-AMD64\swagger-sfclient\<swagger-version>\python_sdk\azure\servicefabric`.
Copy everything inside the swagger `out\debug-AMD64...\servicefabric` folder into the site packages of your virtual environment. The site packages should be located at path (from root): 
`<your-environment>\Lib\site-packages\azure\servicefabric`. You can delete all items in
the `servicefabric` folder, including the cache folder, prior to pasting your SDK.

After swapping, you can follow the instructions add a new command as normal.

### Setting target for Travis CI

If this step is needed for development, it means that the Travis CI checks will fail using the public python SDK. To get around this issue, copy the SDK from the swagger out folder into `<root>/customSDK`. The path should then contain `<root>/customSDK/servicefabric/service_fabric_client_ap_is.py`.

Travis CI will pick up this uploaded custom SDK if there is an 'Unreleased' section in the README file.

## Documenting

All public facing documentation should be placed in the help files rather than as function docstring. Avoid copying the help documents directly from `service_fabric_client_ap_is.py`. 
