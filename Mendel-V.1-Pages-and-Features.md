### Normal User Flow  
- Login, Tagging View, LogOut  
- Additional Features: Help Page, User Profile Picture drops down into status bar/ graphic on tagged words
  
  
  
## Login   
  
In order to tag keywords, users must **log in** or create a new profile.
  

  
## Tagging View    
  
Once a user has logged in, the user will be directed to the Tagging View, where users can select which categories to label an individual keyword with. A keyword can be **Skipped**, labelled as a **Stopword**, or assigned one or more categories. Users also have the ability to **Add a Category**, as the categories are meant to evolve over time.  
  
All keywords that have been assigned a custom category will require additional review by an admin user.  
  
Keywords will be pulled into Mendel via a Keyword CSV (keyword, part of speech, frequency of appearance in the original data set). For the first iteration of Mendel, data normalization will be done external to the Mendel application.
  
The tagging view also shows contextual information and additional metadata on each keyword:  
- The keyword's context within the original data set: the context will be pulled from Solr, which will search Document CSVs stored in Django for this purpose (keyword, context)  
- The keyword's definition or Google results: pulled from an API  
- The keyword's part of speech   
- The keyword's frequency of appearance in the original data set  
  
Users should be able to view the keyword in context AND EDIT the keyword in the "Subject" box. The tagged keyword will then be the new Subject that the User has entered. This allows users to correct obvious typos and add words that show up in the context before or after the given keyword to tag a more meaningful phrase.  
  
A graphic should show how many keywords the user has tagged, as well as how many keywords the user has tagged into each category.  
    

  
## Help  
  
Page containing directions and helpful links/ research.
  
  
## Logout  
  
Logout & thank you Landing Page. The user can log out at any point.  
  
