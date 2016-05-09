## Mendel V.1’s Pages:  

* Login Landing Page (directs to Tagging View)
* Tagging View +profile drop-down in the corner with logout button (directs to Logout Landing Page) and User Profile button (directs to User Profile page)
* User Profile (ability to edit password and personal details)
* Help Page (useful information for our users)
* Logout Landing Page = redirects to Login Landing Page

## How does this thing work?

How do we feed Mendel and what does it show us? The inputs for Mendel will be provided in the following ways:

Keyword CSV: contains 'keyword', 'frequency', and 'part of speech'. 
This CSV will be generated via natural language processing. The input for that will be historical Source Product Requests and Responses, as well as historical search queries on .COM. 
Document CSV: contains 'keyword' and associated ‘document.' This pairing is called context.
Each context can only have one keyword. One keyword can have many contexts. The document for each context is the 10 words before and the 10 words after the keyword. Each context should therefore contain 21 words.

The Keyword CSV is fed directly into Mendel. On the front end, Mendel displays the keyword as "Subject" and frequency as "Frequency". 

The Document CSV is stored in Django, and indexed into SOLR via Django Haystack. When Mendel receives a keyword, it queries SOLR for the context associated with that specific keyword. Mendel displays the SOLR result as context on the front end, and saves the context in its database.

Mendel also displays the definition of the displayed keyword, pulled via a dictionary API (http://www.dictionaryapi.com/). 


Then what does the user do? TAG STUFF OF COURSE!!

Before tagging the keyword, the user is able to edit the keyword itself by clicking on the keyword and typing. For example, if the word was spelled "porcelaine", the user can edit the field to read "porcelain". Another example: based on the reading the context, if the user determines that "fire" is only a useful keyword in the context of "fire rated", then the user can edit the subject field to read "fire rated".

The user can then select tags to assign to the keyword. The user can do so either by clicking on individual tags to select them OR by using the top command line to type the names of the desired tags. Based on what the user types, tags will automatically highlight, and the user can press ENTER at any time to select the tag. The user can select any number of tags. However, if the user chooses STOP WORD or UNDEFINED, the user cannot select any other tags. The user can also add a new tag by typing in the new tag into the command line and selecting +NEW TAG. 

To assign the tags to the keyword and go onto the next one, the user should press SHIFT+ENTER. The user will then see the next keyword for tagging. Rinse and repeat. 

The user can also skip keywords by pressing “Next”
The user can also go back and redo words by pressing “Prev”


What does the data output look like?

On the back end, the action of tag assignment creates a REVIEW OBJECT. A review object contains the user, the status, context, the chosen category, and the keyword.

If the user edited the given keyword, the review object will store that PROPOSED keyword. The original keyword is preserved by the CONTEXT object, which contains the document and the original keyword provided to the user. This way, when we are reviewing for quality, if there is a proposed change to a keyword, we will only pass approval on this proposed change if it has been made more than __ times by __ separate users.
We want EVERY context to be reviewed 2 times (by 2 separate users). Let's say that the word "porcelain" has been used 20 times (20 different contexts), and we want not only the keyword to be reviewed, but for every context to be reviewed by someone, and for every context to be reviewed three times by separate users. That means that each of the 20 contexts get 3 reviews by unique users, which means that the keyword "porcelain" gets reviewed a total of 60 times. The same person can review the same word in multiple contexts; however, the same person CANNOT review the same CONTEXT multiple times.
If the user designated multiple tags for the same keyword, then EACH tag designation creates a separate review object. For example, on the front end, the user says that "silver" is both a Color and a Material. On the back end, 2 review objects are created; one storing keyword as silver and category as color, and the other storing keyword as silver and category as material.

(Later on: we will be reviewing the REVIEW OBJECTS for mistakes. We will also be looking at the REVIEW OBJECTS to determine which review objects will supply us with our genes, the curated keyword+category pairings that we will use to tag things like Projects, Firms, Brands, etc.)

All output data should be stored in simple, non-hierarchical tables for storage and for later application/ organization.


How is a user supposed to know what to do? Instructional dialogues on tagging view:

Tagging view will show useful instructions depending on what you type in the command line. [Yatrik]

If you hover over each category, the hover will show you:
a basic description of what that category is (definition)
how many words (total, not just for the user) have been tagged into the category by ALL users
the first 50 words that have been tagged into that category


User Profile Dropdown: 

You can click on your picture in the upper right-hand corner and it will drop down into a box showing you a button for logging out and a button directing you to the user profile management page where you can edit your password and personal details. The dropdown box will also contain a couple graphics:
Showing you how many words you have tagged
Showing you how many words your other individual teammates have tagged
Showing you many words per which categories you have assigned

The dropdown box will NOT show you: 
How many words there are left to tag. We don’t want our users to get depressed.

This is the opportunity to make it FUN and GAMEY for the users!



A few things to consider:

We need multiple users to be able to use Mendel and tag objects simultaneously without a problem.
We want Mendel to exist separately from Architizer's other applications (non-monolithic). Mendel will be a microservice to start. However, we will provide sufficient integrations capability. Mendel will be a plug-in/ module (???)
Mendel is a great use case for single-page app because users will be scrolling very quickly through words. Use Angular.

Going forward, we are product managing in JIRA: Jira Board 
We will also post some aspects to GitHub for Open Source evangelism.
Don’t use the Trello board anymore unless you’re adding ideas to the FUTURE FEATURES column.
We are developing certain parts of the product Open Source starting Day 1. Somethings to keep in mind:
Parts we’re making Open Source:
The tagging portion of the Genome Project called Mendel: the front-end.
Our top priorities are speed of development and usefulness for Architizer. We should keep in mind that developing for open source should not conflict with these priorities.
Resource from Sean re open source projects: How to Run a Successful Free Software Project


Full List of Categories:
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

