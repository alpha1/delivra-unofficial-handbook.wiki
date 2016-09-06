Delivra comes with 63 build in fields - several reserved for usage and may be limited in the changes that can be made.  Unlike most providers, custom fields cannot be added or removed, only hidden from the admin interface (when editing a subscriber). Additional fields can be purchased, cost unknown.

- Fields must be visible ("Hide this field from account admins" unchecked) to be able to be added to a segment.

###Built in Fields

| Fieldname  | Database Name     | Merge Tag    | Field Type           |
|------------|-------------------|--------------|----------------------|
|Address     |address_           |              |Text                  |
|City        |addresscity_       |              |Text                  |
|State       |addressstate_      |              |Text                  |
|Zip         |addresszip_        |              |Text                  |
|Phone       |addressphone_      |              |Text                  |
|Country     |country_           |              |Text - 100 characters |
|Company     |company_           |              |Text                  |
|Company Size|profilecompanysize_|              |Text                  |
|Industry    |profileindustry_   |              |Text                  |
|Department  |profiledept_       |              |Text                  |
|First Name  |FirstName_         |%%FirstName_%%|Text                  |
|Last Name   |LastName_          |%%LastName_%% |Text                  |
|Full Name   |FullName_          |%%FullName_%% |Text                  |
|Title       |profiletitle_      |              |Text                  |
|Source      |Source_            |              |Text - 200 characters |
|User ID     |userid_            |              |Text                  |
|Additional_ |additional_        |              |Long Text             |
|Birthday    |birthday           |              |Date/Time             |

###Available Custom Fields

Here is how many of each custom field type you get.

|Field Type             |Count  |Notes                                                                                  |
|-----------------------|-------|---------------------------------------------------------------------------------------|
|Text - 200 Characters  |11     |                                                                                       |
|Text - 1000 Characters |7      |                                                                                       |      
|Decimal                |5      |                                                                                       |       
|Integer                |5      |                                                                                       |       
|Unicode Text           |10     |                                                                                       |      
|Date/Time              |6      |                                                                                       |               
|Long Text              |1      |                                                                                       |
|**Total**              |44     |                                                                                       |

| Default Fieldname  | Database Name     | Merge Tag    | Field Type           |
|--------------------|-------------------|--------------|----------------------|
|                    |comment_           |              |Long Text             |
|                    |comment2_          |              |Text - 1000 Characters|
|                    |comment3_          |              |Text - 1000 Characters|
|                    |comment4_          |              |Text - 1000 Characters|
|                    |comment5_          |              |Text - 1000 Characters|
|                    |comment6_          |              |Text - 1000 Characters|
|                    |comment7_          |              |Text - 1000 Characters|
|                    |decimal1_          |              |Decimal               |
|                    |decimal2_          |              |Decimal               |
|                    |decimal3_          |              |Decimal               |
|                    |decimal4_          |              |Decimal               |
|                    |decimal5_          |              |Decimal               |
|                    |number1_           |              |Integer               |
|                    |number2_           |              |Integer               |
|                    |number3_           |              |Integer               |
|                    |number4_           |              |Integer               |
|                    |number5_           |              |Integer               |
|                    |text1_             |              |Text - 200 Characters |
|                    |text2_             |              |Text - 200 Characters |
|                    |text3_             |              |Text - 200 Characters |
|                    |text4_             |              |Text - 200 Characters |
|                    |text5_             |              |Text - 200 Characters |
|                    |text6_             |              |Text - 200 Characters |
|                    |text7_             |              |Text - 200 Characters |
|                    |text8_             |              |Text - 200 Characters |
|                    |text9_             |              |Text - 200 Characters |
|                    |text10_            |              |Text - 200 Characters |
|                    |text11_            |              |Text - 200 Characters |
|                    |unicodetext1       |              |Unicode Text          |
|                    |unicodetext2       |              |Unicode Text          |
|                    |unicodetext3       |              |Unicode Text          |
|                    |unicodetext4       |              |Unicode Text          |
|                    |unicodetext5       |              |Unicode Text          |
|                    |unicodetext6       |              |Unicode Text          |
|                    |unicodetext7       |              |Unicode Text          |
|                    |unicodetext8       |              |Unicode Text          |
|                    |unicodetext9       |              |Unicode Text          |
|                    |unicodetext10      |              |Unicode Text          |
|                    |userdate_          |              |Date/Time             |
|                    |userdate1_         |              |Date/Time             |
|                    |userdate2_         |              |Date/Time             |
|                    |userdate3_         |              |Date/Time             |
|                    |userdate4_         |              |Date/Time             |
|                    |userdate5_         |              |Date/Time             |