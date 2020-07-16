Welcome to the didi wiki!

Just making some notes for the moment.

Given that cli client and config client are exactly that, clients, the consume other packages and so they include dev scripts.

The dev scripts use tsc-watch --build {paths to all other packages needed}

This compiles to release but does not update didi-js installed dependencies which come from npm registry. To get around this a Bootstrap script is included which symlinks the aforementioned dependencies with the release folder. But the final hurdle, the release srcs have not been installed so the bootstrap script should install the release folder dependencies. It would be a good idea to git ignore these node modules and the src folders and possibly delete them on release.

After all of this another ticket should be raised to clean up again.