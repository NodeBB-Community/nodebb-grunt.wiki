**Note: This is not working yet, WIP on `rework` branch.**

# Basic configuration

To overwrite any default configuration it's recommended to create a file suffixed by `.local.json` - such as *license.local.json* or *meta.local.json*.
This way they don't get tracked by `git`.

## git

Within the *git.json* we store the following:

* `providers.*` - Any providers to select from while `grunt init`.
* `defaultProvider` - The default provider to pre-select within `grunt init`.

## licenses

The *licenses.json* contains a list of licenses to select while `grunt init` to be used within the new module.

## meta

The *meta.json* contains a few default values for `grunt init` to be added into the *package.json* of the new module.

## paths

The *paths.json* defines the structure of your working environment.

All paths are relative to the root-directory of nodebb-grunt-development.

* `source.base` - Specifies the path (schema) where to find the actual source of your modules.
* `deploy` - Specifies where to distribute the processed (compiled) modules. This most likely needs to be your *NodeBB-root/node_modules/* directory.
* `tmp` - Specifies where to iterate the compilation steps of the modules.
* `clean.tmp` - Specifies the directory to clean when asked to drop whole temporary data.

## publish

Within the *publish.json* we store the following:

* `source` - `[{command object}]` - Commands to execute when publishing within source-code root.
* `distribution` - `[{command object}]` - Commands to execute when publishing within distribution root.

A `{command object}` is defined as following:

* `cmd` - `string` - Command to execute (e.g. `"git"`)
* `args` - `[string]` - Arguments to pass (e.g. `["add", "-u"]`)

The commands may also be set module-specific within their info files (*/modules/my-module.json*).

# Advanced configuration

Any *.json* files within the *types/* directory get merged into one final configuration object. Similar with the *compilation/* directory.

Thus new configurations are recommended to be stored within separate files (if they should not get tracked by `git` they need to end with `.local.json`).

## types

Within the *types/* directory we store the different kinds of modules that are available while `grunt init`.

A single type needs the following attributes:

* `name` - Human readable name of the type.
* `sort` - Used to order (ascending) all types within `grunt init` selection.
* `compilation` - Which compilation set to use for those modules (more below).
* `setup.base` - The setup directory to be copied for new modules.

While the module creation (`grunt init` after prompts) we copy the `setup.base` directory to the new module source path. Afterwards the type-definition may order some template processing on those files in order to fill module-specific data into the module files.

The following attributes define which files to process and how to identify possible placements.

* `setup.meta.*` - Meta-information to provide while initialization of modules. E.g. the value of `meta.name` could replace occurrences of `${type.name}` (with default regex). 
* `setup.metaReplace.files` - The files to process meta-replace on the content.
* `setup.metaReplace.paths` - The paths to process meta-replace on the file-name.
* `setup.metaReplace.regex` - The regex to find possible placements of meta-data. It needs to define a single matching group to contain the attribute-key (dot-notation) of the variable to fit in.

### meta data variables

TODO list of available meta-data to use for templating

## compilation

Lets define a `{compilation object}` - whose type is either an object, array or string - as following:

|Type|Meaning|
|---|---|
|`object`|`{"compiler": "someCompilerName", [data]}` - The compiler name needs to match any compiler file (without extension) within the *tasks/compiler/* directory.|
|`string`|`"[steps|sets].**.*"` - Resolve compilation object defined somewhere else.|
|`array`|`[{compilation object}]` - Iterate (synchronized) through all given compilation operations.|

### sets

A compilation set is the entry point for compilation.

It specifies a `{compilation object}` for each environment (`dev` for development compilation, `dist` otherwise) to process.

Which set to use for a module gets specified within the modules type definition (see above).

So now a simple sample *config/compilation/\*\*/\*.json*:

### steps

A compilation step is a single `{compilation object}` and needs to get referenced either from other steps or from a compilation set to process.

It is recommended to separate different aspects of compilation into different compilation steps

For example the default *typescript* compilation step does the following:

1. Compile all typescript files within *lib/* with ES5 target.
2. Remove all typescript files within *lib/*; Hence only the compiled files remain there.
3. Compile all typescript files; This time use the default target (ES3) for broader browser support (since script files outside of *lib/* are intended to run on client-side).
4. Remove all typescript files.
