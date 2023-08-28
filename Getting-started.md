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
```