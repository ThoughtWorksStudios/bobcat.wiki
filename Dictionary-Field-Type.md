# Dictionaries

The dictionary field type can be used to generate a value from a list of possibilities. This tool offers a handful of builtin dictionaries, and is able to use custom dictionaries provided by the user.

### Builtin dictionary types

The following is a list of supported dictionary types:

* adjectives
* characters
* cities
* colors
* companies
* continents
* countries
* currencies
* currency_codes
* domain_zones
* email_address
* first_names
* full_names
* genders (Note: the gender dictionary is non-binary inclusive ^^)
* industries
* jobs
* languages
* last_names
* months
* months_short
* name_prefixes
* name_suffixes
* nouns
* patronymics
* phone_numbers
* state_abbrevs
* states
* street_address
* street_suffixes
* streets
* streets
* top_level_domains
* weekdays
* weekdays_short
* words
* zip_codes


### Defining Custom Dictionaries

You can define a custom dictionary by creating a file named for the dictionary name you want. So if you want a dictionary of cat species (i.e. `dict("cats")`), you would create a file called cats (note that there is no extension). 

At this point the cats dictionary is empty which isn't very useful. You can add possible values to the dictionary by adding the values to the dictionary file. Each value should be separated by a newline (\n).

Note: You can specify where "datagen" will look for custom dictionary files using the `-d` argument. If it's not specified, then "datagen" will look for dictionary files where the specification file is located.

Example:
Here's a possible cats dictionary
```
lion
domestic
tiger
panther
bobcat
```

Then you can use the dictionary within your spec file:
```
Person: {
  favorite_animal dict("cats")
}

generate (2, Person)
```
Which would output something like: 
```
{
  "Person": [
    { "favorite_animal": "bobcat" },
    { "favorite_animal": "panther" }
  ]
}
```

### Custom Dictionary Formats and Composite Formats

A good example of composite formats is the full name dictionary format ([full_names_format](https://github.com/ThoughtWorksStudios/datagen/blob/master/dictionary/data/en/full_names_format)). It contains the following 
```
$ cat full_names_format
first_names| |last_names
```
So when you have a specification file like:
```
Person: {
  full_name dict("full_names")
}

generate (2, Person)
```
You'd get output like:
```
{
  "Person": [
    { "full_name": "Rick Sanchez" },
    { "full_name": "Morty Smith" }
  ]
}
```

It's also possible to reference other formats within a composite format:
```
$ cat thing_format
full_names_format| |c###
```
So when you have a specification file like:
```
Person: {
  thing dict("thing")
}

generate (2, Person)
```
You'd get output like:
```
{
  "Person": [
    { "thing": "Rick Sanchez c137" },
    { "thing": "Morty Smith c132" }
  ]
}
```