To build the project, run these commands in the console:
```console
$ git clone https://github.com/APT64/EternalHushFramework.git
$ cd EternalHushFramework
$ python compile.py --build
```
This command will automatically build the project in the output build folder. The build requires cmake and maven, with the `--build` option the script will automatically download them.

To get a list of additional options for the builder run it with the `--help` option:
```console
$ python compile.py --help
usage: compile.py [-h] [-b] [-c] [-r] [-f] [--build_core] [--build_gui] [--build_modules]

A script that automatically builds the EternalHush Framework

optional arguments:
  -h, --help         show this help message and exit
  -b, --build        build the framework
  -c, --clean        clean build files
  -r, --rebuild      clean build files and build the framework
  -f, --force_clean  remove all build files
  --build_core       build core
  --build_gui        build gui
  --build_modules    build modules
```
If you want to build only the GUI, core or modules you can run the builder with the `--build_gui`, `--build_core` or `--build_module` respectively. This will automatically place the collected artifacts in the `build` directory.

The `--clean` option will force the builder to run `mvn clean` and remove the `build` directory, and the `--force_clean` option will also remove the downloaded tools. 

The `--rebuild` option is the equivalent of `compile.py --clean && compile.py --build`
