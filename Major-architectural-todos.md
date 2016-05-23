### figure out how we let people choose the kind of data they want in each field
Unlike Drupal 7 each field only has it's own individual instance configuration. There is no longer a config for the field globally when reusing existing fields. This means that we only need to account for the individual instance which will save on complexity.

Given that during proof of concept we will only be addressing the default field types we have the ability to set up default settings.

`https://www.dropbox.com/s/jg4yswujyovvtqv/Screenshot%202016-05-23%2009.41.33.png?dl=0`
![Default Field Types](https://www.dropbox.com/s/jg4yswujyovvtqv/Screenshot%202016-05-23%2009.41.33.png?dl=0)

TODO: we will need to create an API for other field type modules that will allow the maintainer the ability to add default settings if she chooses.

### do we want to support adding custom text into fields along with faker data?


### how do we make that UI intuitive and not super painful?
