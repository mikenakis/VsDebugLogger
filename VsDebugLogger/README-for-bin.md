# VsDebugLogger (deployed copy)

This folder holds the deployed copy of VsDebugLogger. This is the copy to run: Windows locks the files of a running program, so a copy running from the build folder would make the next build fail.

Do not edit anything here. The files are generated, and the next build overwrites them, including this README.

## How the files get here

Each successful build, in any configuration, runs `post-build-step.bat` from the project folder, which:

1. Asks this copy to quit, if it is running, by sending the command `Quit` to its named pipe. If it has not exited within 5 seconds, it is killed, and the build reports a warning.
2. Copies the changed files of the build output here. Files that the build no longer produces are not removed. If the copy fails, the build fails.

The post-build step does not start this copy again. Failed builds do not touch this folder.
