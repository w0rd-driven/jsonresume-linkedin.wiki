## Logical mapping of JSON Resume fields to LinkedIn counterparts

* name -> formattedName
* label -> headline?
* picture -> pictureUrl (save locally first?)
* email -> emailAddress
* phone -> phoneNumbers
* website [Not exposed via API]
* summary -> summary
* location -> mainAddress
* profiles
    * linkedin -> publicProfileUrl
    * twitter -> primaryTwitterAccount
    * github [manual entry]
* work -> positions
* volunteer -> volunteer, projects
* education -> educations
* awards -> honorsAwards
* publications -> publications
* skills
    * certifications -> by keyword
    * skills -> categories by keyword
* languages -> languages
* interests -> interests
* references -> recommendationsReceived
