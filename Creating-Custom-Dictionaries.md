## Definition

Defining a basic custom dictionary is fairly straight forward.

1. Create a file named for the dictionary name you want. For example, if you want a dictionary of cat species (i.e. `dict("cats")`), you would create a file called cats (note that there is no extension). This will be where the list of possibilities will be located.
```
$ touch cats
```

2. At this point the cats dictionary is empty which isn't very useful. You can add possible values to the dictionary by adding the values to the dictionary file. Each value should be separated by a newline (\n). See the example bellow:
```
$ echo -e "lion\ndomestic\ntiger\npanther\nbobcat" > cats
$ cat cats
lion
domestic
tiger
panther
bobcat
```

At this point, you've successfully created a custom dictionary. You can now use this dictionary in your spec files.
```
$ cat person.lang
Person: {
  favorite_animal dict("cats")
}

generate (2, Person)
$ ./datagen person.lang
$ cat entities.json
{
  "Person": [
    { "favorite_animal": "bobcat" },
    { "favorite_animal": "panther" }
  ]
}
```

**Note:** You can specify where bobcat will look for custom dictionary files using the `-d` argument. If it's not specified, then bobcat will look for dictionary files where the specification file is located.

## Dictionary Formats

Dictionary files with the filename suffix of `_format` contains a list of formats for possible values instead of a list of possible values. 

There are a few key components to dictionary formats:

### Numeric formats

The pound sign is used represent an arbitrary integer. So when you get a value from the dictionary each `#` will be replaced by in integer. 

A simple example is the phone numbers dictionary:
```
$ cat phone_numbers_format
#-###-###-####
###-###-####
cat person.lang
Person: {
  phone dict("phone_numbers")
}
generate(3, Person)
$ ./bobcat person.lang
$ cat entities.json
{
  "Person": [
    {
      "phone": "1-123-432-1234"
    },
    {
      "phone": "321-654-9876"
    },
    {
      "phone": "7-666-666-1234"
    }
  ]
}
```



### Composite Formats

A composite dictionary is a dictionary that is made up of other dictionaries. A good example of composite formats is the full name composite dictionary ([full_names_composite](https://github.com/ThoughtWorksStudios/datagen/blob/master/dictionary/data/en/full_names_format)). It contains the following: 
```
$ cat full_names_composite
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
It's important to note that composite dictionaries filenames must have the suffix `_composite` or they will not be processed as a composite dictionary. 

It's also possible to reference other composite dictionaries as well:
```
$ cat thing_composite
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