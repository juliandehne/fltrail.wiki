# This is a dev guide to the survey project 

## Finding the relevant parts of the project

* First, the items are loaded from the excel sheet into the DB: The relevant class is: The unipotsdam.gf.modules.group.preferences.survey.SurveyPreparationHelper
* Secondly, the SurveyView Class deals with the request from the survey.js framework. It forwards to The SurveyMapper Class that loads the survey from the db
* Thirdly, the GroupAlMatcherClass (unipotsdam.gf.modules.group.preferences.groupal.GroupAlMatcher) converts the results to GroupAl compatible result, sends the data to the groupal endpoint and maps the result to the database structure.