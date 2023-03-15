This page describes the steps for installation & deployment of RankMaster.
### Requirements
To run this project, you will need django with a version above 4.1. You can check if you match this requirement with the following:
`python -m django --version`

You may also need to install the Python MongoDB driver PyMongo:
`pip install pymongo[snappy,gssapi,srv,tls]`

### Installation

Please download this project first. You can do so by going to the project's repository [homepage](https://github.com/Kevin37Li/rank-master), click on the button labeled 'Code', and download it as a zip.

You can also run the following to download:
`git clone https://github.com/Kevin37Li/rank-master.git`

### Deployment

To run this project, first start by entering the 'react-frontend' folder and creating a production build:
```
cd rankMaster
cd react-frontend
npm run build
```
Next, go back to the rankMaster folder and launch the server:
```
cd ..
python manage.py runserver
```
You should be able to see something similar to the following:
```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
March 15, 2023 - 12:57:19
Django version 4.1.6, using settings 'rankMaster.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```
Please go to the site shown and append it with 'myApp' (ex. http://127.0.0.1:8000/myApp/) to run RankMaster.