1. Source files (`configure.ac`, `Makefile.am`)
2. Platform-independent generated files. (`configure`, `Makefile`, `parser.c)
3. The results

It is more complex.


Git repository - without autoreconf-generated files
Source release - with autoreconf-generated files (`configure`, `install-sh` etc).

And we use Autotools.

# Source code

# Preparing source release