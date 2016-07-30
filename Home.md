Welcome to the delivra-unofficial-handbook wiki!

#Glossary 
####Account
Your account grouping that holds all your custom fields, forms, contacts, sender data, reports and more. You may have multiple accounts that one user can access. Accounts can be used to separate business entities like being able to access multiple clients, or can be used for separate lists (But that works best as one account per list)  
Extra sub accounts are $150 each or 10 for $1000. (As of 7/30/2016)

#FAQ 
Q: I have multiple accounts, and contacts that will be in multiple accounts. Will I be billed for each contact for each time they appear in an account?  
A: Yes - emails are unique to an account, so if one email is in 3 accounts, you will be billed as having three emails.

Q: Do I have to have an unsubscribe link?  
A: Yes and no, I have been told you have to have a preferences link in the email, which has to have a link to unsubscribe, but you do not have to have an unsubscribe link in the email itself.

Q: The Subscribe form uses input `type="textbox"`...I didn't think that was a valid type?  
A: It's not, it's a bug or bad coding  

Q: I can't edit an HTML document once uploaded?  
A: Yep, you can't. Supposedly there is an HTML editor you can ask to have turned on, but they will try to push you not to as it is unsupported.

Q: What are categories?  
A: Categories are close to what most other emails providers would call lists. When you create a category, that category can be send an email immediately using a premade segment.  

Categories can also be used to build segments - which allow them to also be used to act as an opt out as well.   

You can use categories to define each different type of mailing you do, or every list you send to from another email provider.  

Categories can be used when creating a custom segment (Both IN CATEGORY and NOT IN CATEGORY)
You can write segments using multiple categories (Subscriber is in CATEGORY A, and NOT IN CATEGORY B OR CATEGORY C)

Multiple category fields can be added to any subscribe / preference form. Each category field allows you to pick some or all categories to be displayed in that section.  
For instance if you have these following categories:  
Newsletter 1  
Newsletter 2  
Newsletter 3  
Feedback and Surveys
Partner Emails  
  
You may not want to show all five of those options in the same group. But with categories you can have two category fields on a subscribe form, one category field for newsletters and one for all other emails in which case your first field, you would select only the three newsletters, and the second category field could have one or both of the remaining options.

Q: How do categories differ from Custom Fields?  
A: Custom fields can be used in merge tags inside of To lines, subjects and emails and can be used to customize the content in an email built using the drag and drop editor. Categories 
Custom fields are limited in number (More are available for an additional fee)

Q: How do categories differ from Segments?  
A: Categories are simplier to use (Subscribe and unsubscribe) and don't use custom fields to store data. Each category also stores a subscribe and unsubscribe data per subscriber.  
Categories create a segment automatically.  
Categories can be used when creating a custom segment (Both IN CATEGORY and NOT IN CATEGORY)

#Fields
##Subscribe Form Values

###Field: Confirm
name = `confirm`  
type = `hidden`  

|Value Options  | description                                        |
|---------------|----------------------------------------------------|
|one            | Send one confirmation message                      |
|one_hello      | Do not confirm and send only one hello             |
|many_hello     | Do not confirm and send one hello for each account |
|none           |Do not confirm and do not send hello message        |

###Field: Source
name = `confirm`  
type = `hidden`  
The subscribe source of a subscriber. Seems like it should be the name of web form.  

###Field: List
name = `list`  
type = `hidden`  
The account name.

###Field: DlvListID
name = `DlvListID`  
type = `hidden`  
Integer value of your list ID

###Field: DlvWebFormID
name = `DlvWebFormID`  
type = `hidden`  
36 character random alphanumeric ID of your web form




