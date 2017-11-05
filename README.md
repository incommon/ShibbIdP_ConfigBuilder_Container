# ShibbIdP_ConfigBuilder_Container

This container runs the configBuilder script and generates a Shibb IdP config for TIER releases.

The config is written to /output in the container, which users should bind-mount to a directory of their choosing.

The result is a zipfile with a Shibb IdP/Tomcat config.

Build this container like this: docker build -t tierconfigbuilder .

Run the container like this: docker run --interactive --tty -v $PWD:/output -e "BUILD_ENV=LINUX" tier/shibbidp_configbuilder_container

After answering the questions in the configBuilder, your config will be a zipfile in a child directory of the current directory named 'myconfigs' and should work on either a Linux or a Windows release.
