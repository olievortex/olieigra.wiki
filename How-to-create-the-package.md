This is the process to follow to build the olieigra package.

# Prerequisites
We will need the build package to perform a build.

    conda activate your_environment
    conda install build

# Configuration
The version number should be updated in the pyproject.toml file. Update the version setting in the project section. Save and close.

    [project]
    version = "0.0.1"


# Build
Now we can build olieigra. The wheel file will be created in the /dist folder.

    cd /repository/root/directory
    python -m build
