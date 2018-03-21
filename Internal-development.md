This page is for Service Fabric internal developers who are adding commands
which take dependency on a not yet released version of the python SDK.

## Setting Target to Unreleased Python SDK

The easiest way to set up for internal development work is to complete the regular
[setup steps](Developer-setup.md). After following those steps, simply swap out
the downloaded Python SDK with one containing the changes you want to test against.
To swap:

1. Build the version of Swagger containing the changes you want.
2. Copy the Python SDK generated into the environment folder of your virtual environment.

The generated Python SDK from Swagger can be found in the out folder. It should be at 
`out\debug-AMD64\swagger-sfclient\<swagger-version>\python_sdk\azure\servicefabric`.
Copy everything inside that folder into the site packages of your virtual environment, which 
should be located at path (from root): 
`<your-environment>\Lib\site-packages\azure\servicefabric`. You can delete all items in
the `servicefabric` folder, including the cache folder, prior to pasting your SDK.

After swapping, you can follow the steps to add a new command as normal.

## Documenting

All public facing documentation should be placed in the help files, and not as part of docstrings in the function.
