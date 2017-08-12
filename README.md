# ShibbIdP_ConfigBuilder_Container

This container runs the configBuilder script and generates a Shibb IdP config for TIER releases.

The config is written to /output in the container, which users should bind-mount to a directory of their choosing.

The result is a zipfile with a Shibb IdP/Tomcat config.
