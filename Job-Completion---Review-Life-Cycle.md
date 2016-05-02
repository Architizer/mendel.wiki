## Login ##  
  
In order to tag keywords, users must **log in**.  
  
## User Management/ Profiles ##  
  
Users can modify their individual profiles and view their permissions level.  
  
## Job Setup/ Management/ Review ##   
  
From this view, Admin Users can **Create** a job, **Assign** a job to another user, **Start** work on a job, **Resume** a paused job, **Review and Edit** their completed work on a job, and **Accept** finalized jobs that have been sent by Normal Users.  
  
From this view, Normal Users can **Start** a job that has been assigned to them, **Resume** a paused job, **Review and Edit** their completed work on Job, and **Send for Approval** for jobs that they have completed and wish to finalize.  
  
## Tagging View ##   
  
Once a user has chosen to Start or Resume work on a job, the user will be directed to the Tagging View, where users can select which categories to label an individual keyword with. A keyword can be **Skipped**, labelled as a **Stopword**, or assigned one or more categories. Users also have the ability to **Add a Category**, as the categories are meant to evolve over time.  
  
All keywords that have been assigned a custom category will require additional review by an admin user.  
  
Keywords will be pulled into Mendel via a Keyword CSV (keyword, part of speech, frequency of appearance in the original data set). For the first iteration of Mendel, data normalization will be done external to the Mendel application.
  
The tagging view also shows contextual information and additional metadata on each keyword:  
- The keyword's context within the original data set: the context will be pulled from Solr, which will search Documents stored in Django for this purpose  
- The keyword's definition or Google results: pulled from an API  
- The keyword's part of speech:   
- The keyword's frequency of appearance in the original data set  
  
A user can choose to pause tagging in the middle of a Job and return to it at a later time. A counter will show how many keywords the user has finished tagging/ how many keywords remain.  
  
Once the user has reached the last word in a Job, he or she gets a badge for completing the Job. At this point, the user is able to Review the Job to see his


A user can stop tagging during a Job and return at a later time. Once a user has completed a Job, he/she is able to 
  
Data is inputed into Mendel in the following way: