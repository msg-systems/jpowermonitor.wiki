The demo project can be built using the gradle command:
`gradlew shadowJarDemo`

Start the agent using the demo project like this:

`java -javaagent:.\build\libs\jpowermonitor-<version>-all.jar[=path-to-jpowermonitor.yaml] -jar .\build\libs\jpowermonitor-demo-<version>.jar [runtimeSeconds] [cpuThreads]`
