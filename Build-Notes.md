# CMake
* Set UVCDAT_DIR to UV-CDAT's **install** directory
* Set ParaView_DIR to ParaView's build directory ([uvcdat-build-dir]/build/ParaView-build if built by uvcdat)

# Diagnostics Tool Installation
* git clone git@github.com:UV-CDAT/uvcmetrics.git
* source bin/setup_runtime.sh or bin/setup_runtime.csh in the UV-CDAT's install directory
* run python setup.py install in the uvcmetrics's source directory

# Database Initialization
* run python manage.py syncdb  (if using sqlite3, this will create a database file as specified in the database NAME field inside settings.py which should be an absolute path).



 