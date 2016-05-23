### figure out how we let people choose the kind of data they want in each field
Unlike Drupal 7 each field only has it's own individual instance configuration. There is no longer a config for the field globally when reusing existing fields. This means that we only need to account for the individual instance which will save on complexity.

Given that during proof of concept we will only be addressing the default field types (see image below) we have the ability to set up default settings.

![Default Field Types](https://github.com/drnikki/fakermaker/wiki/images/field_types.png)

We can make choices based on the default Faker Provider types: address, barcode, base, biased, color, company, datetime, file, image, internet, lorem, misc, payment, person, phonenumber, text, useragent and uuid. Each/many of these will map to an existing field type to give us a starting point for the list of options (either token or select list).
Ideally, once a user selects an option we can present them with one or more text fields that represent the agruments that each function expects. In some instances the provider will also have variants that will need to be addressed. If you look at the Person Provider class you will find name, firstName, firstNameMale, firstNameFemale, etc. these could be managed with radio button/checkbox options. 

![Person Example](https://github.com/drnikki/fakermaker/wiki/images/person_example.png)

TODO: we will need to create an API for other field type modules that will allow the maintainer the ability to add default settings if she chooses.


### do we want to support adding custom text into fields along with faker data?
I am not either way regarding this. I am familiar with how you have used it on other projects but I am not sure it has a place in all instances. In the case of long text I can see that it would be helpful to differentiate between an entities body field and another textarea field. In the case of text fields however I believe it unnecessarily cuts into the limited number of characters and produces a less than real world example. That being said we could do something like the following:
![Text Example](https://github.com/drnikki/fakermaker/wiki/images/text_example.png)


### how do we make that UI intuitive and not super painful?
