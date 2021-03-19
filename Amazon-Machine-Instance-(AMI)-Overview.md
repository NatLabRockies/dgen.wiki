(Forthcoming)

In an effort to provide users with an easier alternative to setting up and running the model via the Docker-Anaconda workflow and to leverage cloud computing resources the dGen team has developed several Amazon Machine Instances (AMIs). 

There are several public AMIs available for users to copy and use. These include versioned AMIs and template AMIs.

#### Versioned AMIs:
- A specific version of the open source model code and compatible database is already setup and ready to be run based on user configuration.
- All of the data in the database and agents needed to run the model for all geographic resolutions (e.g. national, ISO, and or state) and sector (commercial and or residential) is already present.
- type 1 versioned AMIs have model code that is cloned from a particular version of the model on github, but the code is not connected to github.
- type 2 versioned AMIs require the user to clone their fork of the model code version so it is connected to their github. The database is already setup and compatible with the version.
- Type 1 and Type 2 AMIs will come in two sizes: 64GB and 128GB
- Users can resize these as needed. See the instructions below for resizing AMIs.

 
#### Non-Versioned AMI:
- Postgres is setup and agents files are already in the AMI. A user will need to restore their custom database from a .sql backup file.
- The user will need to clone their fork of the model code and ensure that their code and database are compatible.
- This AMI will only come in one size: 32GB
- Users who want to use this kind of AMI for national level runs will need to resize the instance to at least 64GB.
