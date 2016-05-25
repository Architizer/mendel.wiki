### What is Mendel V.1? 
Mendel is a tool for tagging keywords from sets of data.

We get keywords inputted, we read where the keyword came from and what it is, and we assign tags to it. Simple.


### Mendel V.1’s Pages:

1. Login Landing Page (directs to Tagging View)  
2. Tagging View   
3. User profile drop-down:  
My Account view:  
Edit user login info  
Logout (directs to Login landing page)  
My Statistic view: view how many words tagged into how many categories, how many words you have tagged  
Help drop-dow:: how-tos and definitions of all categories  
About drop-down: about the Mendel project  


### How does this thing work?

**How do we feed Mendel and what does it show us? The inputs for Mendel will be provided in the following ways:**

Keyword CSV: contains 'keyword', 'frequency', and 'part of speech'. 
This CSV will be generated via natural language processing. The input for that will be historical Source Product Requests and Responses, as well as historical search queries on .COM. 
Document CSV: contains 'keyword' and associated ‘document.' This pairing is called context.
Each context can only have one keyword. One keyword can have many contexts. The document for each context is the 10 words before and the 10 words after the keyword. Each context should therefore contain 21 words.

The Keyword CSV is fed directly into Mendel. On the front end, Mendel displays the keyword as "Subject". 

The Document CSV is stored in Django, and indexed into SOLR via Django Haystack. When Mendel receives a keyword, it queries SOLR for the context associated with that specific keyword. Mendel displays the SOLR result as context on the front end, and saves the context in its database.

Mendel also displays the definition of the displayed keyword, pulled via a dictionary API (http://www.dictionaryapi.com/). 


### Then what does the user do? TAG STUFF OF COURSE!!

Before tagging the keyword, the user is able to edit the keyword itself by clicking on the keyword and typing. For example, if the word was spelled "porcelaine", the user can edit the field to read "porcelain". Another example: based on the reading the context, if the user determines that "fire" is only a useful keyword in the context of "fire rated", then the user can edit the subject field to read "fire rated".  

The user can then select tags to assign to the keyword. The user can do so either by clicking on individual tags to select them OR by using the top command line to type the names of the desired tags. Based on what the user types, tags will automatically highlight, and the user can press ENTER at any time to select the tag. The user can select any number of tags. However, if the user chooses “Delete” (marked as stopword) or “I don’t know” (marked as undefined/ flagged for additional review), the user cannot select any other tags.  

Pressing “Next” or SHIFT+ENTER does two things:  
Assigns the selected tags to the context (each category selection creates a unique review object) - The tags behave as checkboxes. The “Next” button is the commit.  
Loads the next context (and keyword)  

The user can skip keywords by pressing “Next” without assigning tags  
The user can also go back and redo words by pressing “Prev”  

The user can view the definitions of the categories and the first 10 keywords tagged into that category by hovering over that category or typing that category into the command line as a “Help” section. You can hide the “Help” tips by toggling off.   


### What does the data output look like?  
  
On the back end, the action of tag assignment creates a REVIEW OBJECT. A review object contains the user, the status, context, the chosen category, and the keyword.  
  
If the user edited the given keyword, the review object will store that PROPOSED keyword + category association. The original keyword is preserved by the CONTEXT object that is provided to the user and contains the document and the position of the keyword in that document. This way, we can preserve the keyword history for later review.  

We want EVERY context to be reviewed 2 times (by 2 separate users). Let's say that the word "porcelain" has been used 20 times (20 different contexts), and we want not only the keyword to be reviewed, but for every context to be reviewed by someone, and for every context to be reviewed three times by separate users. That means that each of the 20 contexts get 3 reviews by unique users, which means that the keyword "porcelain" gets reviewed a total of 60 times. The same person can review the same word in multiple contexts; however, the same person CANNOT review the same CONTEXT multiple times.  

If the user designated multiple tags for the same keyword, then EACH tag designation creates a separate review object. For example, on the front end, the user says that "silver" is both a Color and a Material. On the back end, 2 review objects are created; one storing keyword as silver and category as color, and the other storing keyword as silver and category as material.  

(Later on: we will be reviewing the REVIEW OBJECTS for mistakes. We will also be looking at the REVIEW OBJECTS to determine which review objects will supply us with our genes, the curated keyword+category pairings that we will use to tag things like Projects, Firms, Brands, etc.)  

All output data should be stored in simple, non-hierarchical tables for storage and for later application/ organization.  


### How is a user supposed to know what to do?

Help section: a dropdown instructions and tips  
About: a separate landing page describing Mendel and the project  


**User Profile Dropdown: **

You can click on your picture in the upper right-hand corner and it will drop down into a box showing you a button for logging out and a button directing you to the user profile management page where you can edit your password and personal details. The dropdown box will also contain a couple graphics:  

Showing you how many words you have tagged  
Showing you many words per which categories you have assigned  
  
The dropdown box will NOT show you:   
How many words there are left to tag. We don’t want our users to get depressed.  
  
This is the opportunity to make it FUN and GAMEY for the users!



### A few things to consider:

We need multiple users to be able to use Mendel and tag objects simultaneously without a problem.  

We want Mendel to exist separately from Architizer's other applications (non-monolithic). Mendel will be a microservice to start. However, we will provide sufficient integrations capability. Mendel will be a plug-in/ module (???)  

Mendel is a great use case for single-page app because users will be scrolling very quickly through words. Use Angular.  
  


### Full List of Categories: 

STOP WORD  
UNDEFINED  
Building Type (eg. commercial, bank, hospitality, retail, office, etc)  
Room/ Space Type (eg. interior, bathroom, garden, indoor, exterior, etc)  
Architectural Element (notable parts and pieces, eg. wall, ceiling, floor, arch, stairway, vaulting, dome, cantilever)  
Material  
Finish  
Color  
Aesthetic Concepts  
Performance Concepts  
Architectural Style  
Firm Name  
Architect Name  
Continent  
Country  
State  
City  
Product Type  
Price Concepts  
Units  
Manufacturer Name  
  
