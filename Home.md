Welcome to the delivra-unofficial-handbook wiki!

#Glossary 
####Account
Your account grouping that holds all your custom fields, forms, contacts, sender data, reports and more. You may have multiple accounts that one user can access. Accounts can be used to separate business entities like being able to access multiple clients, or can be used for separate lists (But that works best as one account per list)  
Extra sub accounts are $150 each or 10 for $1000. (As of 7/30/2016)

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




