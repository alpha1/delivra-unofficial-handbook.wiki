| Name                          | Merge Tag        | Description                                 |
|-------------------------------|------------------|---------------------------------------------|
|Recipient's email address      |%%emailaddr%%     |Enters the recipient's email address         |
|Recipient's First Name         |%%FirstName_%%    |Enters the recipient's first name or default |
|Recipient's Last Name          |%%LastName_%%     |Enters the recipient's last name or default  |
|Recipient's Full Name          |%%FullName_%%     |Enters the recipient's full name             |
|Recipient's Full Name & Email  |%%nameemail%%     |Displays the recipients full name, wrapped in double quotes                                     |
|                               |%%memberidchar%%  |                                             |
|                               |%%email.unsub%%   |Unsubscribe from current account             |
|                               |%%email.purge%%   |Unsubscribe from ALL accounts                |
|                               |%%email.confirm%% |Email address to reply to confirm???         |
|                               |                  |Subject Line                                 |
|  ~~Online Version~~           |~~`http://editor.ne16.com/vo/?FileID=[[FileID]]&m=%%merge members_.memberidguid_%%&MailID=%%merge outmail.messageid%%&listid=%%merge lists_.listid_%%`~~ |~~Online Version (For users using ne16.com domain~~      |
|  Online Version w/ Click Tracking |`http://editor.ne16.com/vo/?FileID=[[FileID]]&m=[members_.memberidguid_]&MailID=[outmail.messageid]&ListID=[lists_.listid_]` |Online Version (For users using ne16.com domain      |
| Forward to a friend           | `http://editor.ne16.com/vo/Forward.aspx?FileID=[[FileID]]&m=%%MemberIDGuid_%%&messageid=%%outmail.messageid%%&ListID=%%merge lists_.listid_%%`    | Create a url, from which the subscriber can forward an email to multiple friends, change the subject line, and add additional comments |






