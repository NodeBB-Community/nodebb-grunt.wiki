**Note: This is not working yet, WIP on `rework` branch.**

This is an example workflow for any custom module (plugin/theme/widget/etc.).

# Creation

 * Create a new module if needed by `grunt init`.
 * Remove sample data that is not needed by your purpose.

# Working cycle

## Start file watchers

 * Start `grunt` within NodeBB-root within separated terminal (since it's blocking).
 * Start `grunt dev:my-module` or `grunt dev_skip:my-module` (the former if there have been any changes since last workflow within that module).

## Do your work

Do your work on the module, for some changes NodeBB needs to get restarted (hook-changes, etc.).

# Publishing

Once a new version is ready to get published you need to stop the `grunt dev[_skip]:my-module` process.
Now run `grunt deploy:my-module`. This triggers a git commit and push if needed (you'll be asked for commit message) and npm publish.
If you rather want to check your plugin once more before publishing you may call `grunt dist:my-module` and afterwards `grunt publish:my-module`.