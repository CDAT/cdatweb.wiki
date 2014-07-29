The following instructions are based on cdatweb commit [426c923](https://github.com/UV-CDAT/cdatweb/tree/426c92301d7cccebb056c31f27d709a4000a8b81) and was tested with a default uvcdat build from commit [3689f6d](https://github.com/UV-CDAT/uvcdat/commit/3689f6d6e91473a1ffaf91247536c806a5f2a256).

# Set up environment variables
* Set the environment variable `UVCDAT_BUILD` to the prefix where you built uvcdat.
* Set the environment variable `UVCDAT_INSTALL` to the prefix where you installed uvcdat (default `${UVCDAT_BUILD}/install`).
* Source the setup script from your uvcdat install (`$UVCDAT_INSTALL/bin/setup_runtime.{sh,csh}`).

_Note: The `UVCDAT_BUILD` and `UVCDAT_INSTALL` environment variables are only used to simplify the install
instructions.  They are not necessary for running cdatweb._

## bash example
```bash
export UVCDAT_BUILD="$HOME/uvcdat-build"
export UVCDAT_INSTALL="$UVCDAT_BUILD/install"
source "$UVCDAT_INSTALL/bin/setup_runtime.sh"
```

## cshell example
```csh
setenv UVCDAT_BUILD "$HOME/uvcdat-build"
setenv UVCDAT_INSTALL "$UVCDAT_BUILD/install"
source "$UVCDAT_INSTALL/bin/setup_runtime.csh"
```

# Checkout cdatweb source
```bash
git clone https://github.com/UV-CDAT/cdatweb.git
cd cdatweb
```

As of this writing you will need to checkout the `python-modules-install` branch as it hasn't been merged yet.
```bash
git checkout -b python-modules-install origin/python-modules-install
```

# Install python dependencies
```bash
pip install -U -r requirements.txt
```

# Configure and build
```bash
mkdir build
cd build
cmake -DUVCDAT_DIR="${UVCDAT_INSTALL}" -DParaView_DIR="${UVCDAT_BUILD}/build/ParaView-build" ..
make
```
This will generate everything needed to start cdatweb including a template sqlite database.  You can now start up the cdatweb server by running `./bin/uweb-server`, which you can browse at [http://localhost:8000/](http://localhost:8000/).