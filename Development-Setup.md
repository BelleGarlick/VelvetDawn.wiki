# Development Setup

## Installing
Once git pull head to to the VelvetDawn github dir then run the following:

### Server Dependencies
 - `cd src/server`
 - `pip3 install -r requirements.txt` (a venv is recommended)
 - `cd ../../`

### FrontEnd Dependencies
 - `cd src/frontend`
 - `npm install`
 - `cd ../../`

Go to your IDE (PyCharm Pro is recommended), and update the project structure to the following:
>Source Directories
 - src/server/src
 - src/frontend/src
>Test Directories
 - src/server/src/test
>Excluded
 - src/server/venv
 - src/frontend/node_modules 
 - src/frontend/dist
 - images/
>Resources
 - datapacks/