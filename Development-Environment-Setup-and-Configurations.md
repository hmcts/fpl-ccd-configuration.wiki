## **Prerequisites**
* A GitHub account
* Git installed
* Docker installed with 8GB+ memory assigned to it
* Ask a team member for copies of idam and shared-db private images. A few of us have these as it reduces the wait time and allows new developers have their environments setup whilst waiting to get access to the different services we use.

## Setup Steps
* Launch a Terminal (Command Line Tool)
* Create a folder where you want the HMCTS project files and repositories to live. You can do this from the terminal by typing `mkdir [YOUR_FOLDER_NAME]`
* Navigate into newly created directory. Run `cd [YOUR_FOLDER_NAME]`
* Clone the FPLA project. From the terminal run `git clone https://github.com/hmcts/fpl-ccd-configuration.git`
* Change directory into the just cloned project by running `cd fpl-ccd-configuration`
* Initialise the ccd-docker repository, run the below two commands
  * `git submodule init`
  * `git submodule update`
* Copy over the private docker images (see prerequisites) into this (ccd-docker) directory
* Change directory into the `ccd-docker` (You should be in `fpl-ccd-configuration` at this point) and load the private docker images copied in the previous step. Images can be loaded by running `docker load -i [IMAGE_NAME]`
* Whilst still in ccd-docker directory, run the following commands
   * `./ccd enable backend frontend  sidam sidam-local sidam-local-ccd dm-store`
   * `docker network create ccd-network`
   * `./ccd compose up -d`
   * `./bin/document-management-store-create-blob-store-container.sh`

* Now navigate to parent directory, `cd ..`
* Add required services, `IDAM_ADMIN_USER=idamOwner@hmcts.net IDAM_ADMIN_PASSWORD=Ref0rmIsFun ./bin/configurer/add-services.sh`
* Add users, `IDAM_ADMIN_USER=idamOwner@hmcts.net IDAM_ADMIN_PASSWORD=Ref0rmIsFun ./bin/configurer/add-users.sh`
* Add roles, `IDAM_ADMIN_USER=idamOwner@hmcts.net IDAM_ADMIN_PASSWORD=Ref0rmIsFun ./bin/configurer/add-roles.sh`
* Enable CCD definitions, `./bin/configurer/import-ccd-definition.sh`
* Give it 2-5 minutes (just enough time!) for services to initialise
* Open a web browser and navigate to `http://localhost:3451`. This will redirect you to the ccd web interface.

