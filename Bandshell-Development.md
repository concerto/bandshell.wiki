# For developers: Developing in the development environment

Most end users will run bandshell via its gem, which provides the bandshelld executable to launch the application and daemon. However when working on the app, we want to be able to run it from outside of that environment. There are many ways to do this. This page describes one method.

What this method will accomplish:
* Launch the bandshell server on port 4567
* Bypass the normal network configuration stuff, in case we're running on our personal PC and not a dedicated screen box
* Place the PIDs and output files in the local directory, to avoid permissions problems in case we're not root
* Run directly out of a git clone

## Instructions:
In a bash shell:

```bash
git clone https://github.com/concerto/bandshell.git
cd bandshell
bundle install --path vendor/bundle
export RACK_ENV=development
bin/bandshelld start
```

After invoking the start command, you should see two PID files and two output files created. If the webserver failed to start, look into bandshelld.output for error details. Note that successive runs append to this file so you may want to clear it out occasionally.

You can control bin/bandshelld with the start, stop, zap, and status commands. You can also start it up with the run command to get more feedback on the console, which may be useful for debugging. However this will prevent the background daemon from starting, so settings will not be updated from the server.

### Troubleshooting
If you get binding errors you may need to check and see if IPv6 is enabled. (See issue #24 for more information.)
