# Team Members
* Chakra Pavan Kumar Kota, Class ID: 13 
* Naveena Madepally, Class ID: 17 
* Dharani Muli, Class ID: 18 
* Neha Navgale, Class ID: 19 

# SUMMARY OF PROJECT INCREMENT 2
In this increment we focused on upload and search models functionality. User can upload model files on Viprahub in a category by selecting existing categories. User will be able to then view the top models on the home page and can filter based on categories. We have also provided functionality to search models using keyword and sort the search results.

# DETAIL DESIGN OF FEATURES (USING TOOLS)
## Features 1
* Feature Name: Upload model files on viprahub and store it on mongoDB.
* Feature Description:
1. User is provided with an upload button.
2. Once user clicks the upload button popup for uploading model files opens.
3. In this popup single file upload and multiple file upload features are implemented.
4. User can select a category.
5. Uploaded files are saved in mongodb against the selected category.

## Features 2
* Feature Name: Extracting metadata from uploaded files on viprahub
* Feature Description: Should read data from the meta file and store the data in the MongoDB so that we can performing searching and sorting on models.

## Features 3
* Feature Name: Feature to search models on search page
* Feature Description: User is provided with search option on header. Once user type any keyword and click on search button the search result page will display results based on searched text.

## Features 4
* Feature Name: Feature to sort models on search page
* Feature Description: Should be able to sort the search result based on accuracy and year

## Features 5
* Feature Name: Feature to filter models on home page based on category
* Feature Description: All the existing categories will be displayed on home page. While clicking on any category name the top 3 models of the clicked category based on accuracy will be displayed. 

# IMPLEMENTATION
## Technologies used: Angular, NodeJS, MongoDB, ExpressJS

**Submitted code to GitHub**:    https://github.com/NehaNavgale/VipraHub

# EXISTING DESIGN/SERVICES/REST API
NodeJS API, mongoDB routing

### Posted Report to the Github Wiki: https://github.com/NehaNavgale/VipraHub/wiki/Project-Increment-2
### Posted our source code to GitHub site: https://github.com/NehaNavgale/VipraHub

## WRITE USER STORIES /USE CASE/SERVICE DESCRIPTION

We have written stories in Zenhub, Kindly click on below link to view 
https://github.com/NehaNavgale/VipraHub/issues/44#workspaces/viprahub-5c5b25c9ecb0076f3e899927/boards?repos=168255028

# PROJECT MANAGEMENT:

## Work Completed:

We have completed all the above mentioned 5 features

## Responsibilities:

Neha (story points: 5):
1. Implemented functionality to display deep learning categories on Home page
2. Implemented feature to filter models on home page by clicking category name and displaying top 3 models of the selected category
3. Implemented search functionality on search page.
4. Contributed in the wiki documentation

Dharani (story points: 4):
1. Implemented Login and Registration connectivity with MongoDB.
2. Created common services for components communication.
3. Implemented extracting metadata from uploaded files on viprahub.
4. Contributed in the wiki documentation and report submission.

Pavan Kumar (story points: 4):
1. Implemented sorting functionality.
2. Contributed in the wiki documentation and report submission.

Naveena (story points:10): 
1. Created Mongo DB atlas cluster
2. Added mongo DB connection and routing setup in server file.
3. Created UI for multiple file upload popup.
4. Implemented multiple file upload functionality using GridFS and multer in mongoDB.
5. Documentation

### Work to be Completed:
1. Download a model 
2. Categorization of model 
3. Repository Accessibility  
4. Vote and comment on model 
5. Hosting a model 
6. Testing a model 
7. Track of experiments 

### Issues/Concerns:
1. Facing issues with reloading one component on the button click on another component.
2. Full text search in mongoDB for all the columns in a collection. Found work around by using $or aggregation

# RELATED WORK AND BIBLIOGRAPHY: 
* Model Hub: http://app.modelhub.ai
* Google Seedbank: https://research.google.com/seedbank/ 
* GitHub
