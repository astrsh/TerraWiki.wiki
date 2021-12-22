The majority of config development involves creating and manipulating [configuration files](https://en.wikipedia.org/wiki/Configuration_file). *In the context of config development*, configuration files (or simply *configs*) are files contained within a [config pack](./Config-Packs) that define data that Terra uses to determine how worlds generate.

## File Formats

Typically, configuration file formats in applications are based on [data-serialization languages](https://en.wikipedia.org/wiki/Serialization) such as JSON, XML, and YAML.

In Terra the file formats used in config packs are flexible, as the functionality for reading and parsing different formats is provided via addons - this allows flexibility for developers to use whatever format they're comfortable in. Files contained inside a [config pack](./Config-Packs) will only attempt to load as configuration files if a **language addon** is installed that supports the file type. 

### YAML

The standard file format / language supported in Terra configurations is [YAML](https://en.wikipedia.org/wiki/YAML), as support for it is included as a core addon - meaning you do not have to install anything additional. Because of this, YAML will be the primary language used in examples and guides on this wiki.

The YAML language addon loads text files with the extension `.yml`, which are required to abide by the [YAML spec](https://yaml.org/spec/) in order to load correctly. 

### Creating a Config File

When prompted to create a new config file, it is implied that you should create a new file using a format supported by your installed *language addon(s)*.

The process of creating a standard YAML based config file simply involves creating a new text file with the extension `.yml`. This will be the assumed process of creating a new config file if you have not installed any other language addons.

## Config Data Structures

When writing config files, it is good to have an understanding of how the data is represented when read by Terra, especially for use in interpreting config documentation.

### Types

The main concept to understand is that of **data types** or simply **types**. Types tell us *how data should be defined*, *what is expected of that data to contain*, and *how that data will be used*. Typically when writing configs the data type will be inferred, but in many cases you will need to explicitly tell Terra what type you want to use. A piece of data that has a type is something we will call an **object**.

All config files define a single object, which we will call a **top level object**. Let's create create a new config file in YAML where the top level object is of type **integer**. Integers represent whole numbers and as such, are written as whole numbers like so:

```yaml
42
```

Another simple type is a **string**. Strings can be thought of simply as text:

```yaml
This is a config of type string.
```

By themselves, integers and strings aren't too useful, until we start assigning labels to them. We can do that using a type called a **map**.

A map is a collection of objects, referred to individually as **values**, where each **value** in the collection is labelled by another object called a **key**. A key and a value together are called a **key-value pair**.

In YAML, a map is typically defined by writing the key (usually a string), proceeded immediately by a colon and a space `: ` which is finally proceeded by the value. Here we will make a new config where the *top level object* is a *map*:

```yaml
this is a key: this is a value
```

Since maps are *collections* of objects, we can list multiple key value pairs within the map like so:

```yaml
integer: 42
string: Here is some text.
```

Because values can be of any type, It's possible to nest *maps inside other maps*.

For simple data types like integers and strings it is clear which key corresponds to which value, as they are typically contained on the same line, but maps may span multiple lines, so we need a way of defining which map belongs where. In YAML, we can specify this kind of relationship via *indentation* - which is simply how many spaces come before the key one a line. We conventionally use two spaces to indicate 'one level' of indentation in YAML configs.

Here is a demonstration of nesting, where we have a map being used as a value of our top level map:

```yaml
parent key:
  child key: value
  sibling key: another value
```

You can see that the map containing `child key` and `sibling key` is indented by two spaces, and is defined under the `parent key` key, signifying that it belongs to that key.

In addition to maps, we can also use **lists** to indicate a collection of data. Lists differ from maps in that each object called an **item** in a list is not given a unique key, but is instead identified by It's position as defined in the list.

In YAML, lists are denoted by prefixing objects with dashes `-` of the same indentation like so:

```yaml
- A string
- Another string
- The final string
```

### Data Structures

We can combine these different types to represent complex data structures, here is an example representing a shopping list, and some appointments:

```yaml
shopping-list:
  - item: 1L Milk
    amount: 2
    cost-per-item: 2.0
  - item: Carton of Eggs
    amount: 1
    cost-per-item: 4.5

appointments:
  - name: Haircut Appointment
    date: 24.04.22
    start-time: 9:45
    end-time: 10:15
  - name: Doctor Appointment
    date: 13.05.22
    start-time: 3:15
    end-time: 4:15
```

In this example, our top level object is of type *map*, which contains two keys `shopping-list` and `appointments`. The value of both keys are *lists*, where each *item* in each list contains a *map*.

### Referencing a Config Key

When referring to keys nested inside maps, we use a combination of the parent key(s) separated by dots `.` to identify the desired key. For example in the following config, we can see the key `animals.koala.color` has the value `grey`:

```yaml
description: A zoo of Australian animals.
animals:
  koala:
    color: grey
    legs: 4
  kangaroo:
    color: brown
    legs: 2
```

### Template Types

Most configurations follow what we will call a **template**. Templates are special versions of maps which specify rules on how the contained data must be structured. These rules typically involve *required* and *optional* keys, as well as the types of the corresponding values. Many templates exist within Terra and can all be regarded as their own separate types.

For the sake of explanation, let's introduce a template type called `AnimalTemplate`. The `AnimalTemplate` type specifies:

- A key called `color` must be included with a value of type `string`

- A key called `legs` must be included with a value of type `integer`.

Using the example config above, we could say that the values of both `animals.koala` and `animals.kangaroo` are of our new type `AnimalTemplate`, and can be validated and used internally by the config loader. We can then document `AnimalTemplate` like so:

---

#### `AnimalTemplate`

Defines the attributes of an animal.

###### REQUIRED KEYS

`color`: String

- The color of the animal.

`legs`: Integer

- How many legs the animal has.

---

But how does the config loader magically know that `animals.koala` and `animals.kangaroo` should be interpreted as type `AnimalTemplate` and not any other type? .. Well it doesn't yet .. Not unless the object they're contained in abides by a template too. In that case, let's declare another template called `ZooTemplate`. Our new template specifies:

- A key called `description` of type `String` can optionally be specified to describe the zoo.

- A key called `animals` of type `map`, where the keys are of type `string`, and the values are of type `AnimalTemplate`.

We can now use `ZooTemplate` as our type for the top level object - but what determines the top level object type to be `ZooTemplate`? This is where we introduce the concept of **config types**. 

### Config Types

In cases like above, sometimes it

We employ a standard way of specifying the type of ob is via the `type` key. This works this by setting the [template type](#Template-Types) of the map it's defined in based on the specified value. This specified value is typically something called a **registry key**, which is used internally to retrieve the template type.

Continuing with the example config from above, we can indicate that the config's top level object will be of type `ZooTemplate` by adding a `type` key to a map (which in this case is a top level map). Let's say `AnimalCollectionTemplate` is **registered** internally via the registry key `ANIMAL_COLLECTION`:

```yaml
type: ANIMAL_COLLECTION
description: A collection of Australian animals.
animals:
  koala:
    color: grey
    legs: 4
  kangaroo:
    color: brown
    legs: 2
```

The `type` key can always be used for top level maps within config files, as this is the primariy method of indicating what the config file's purpose is. It is convention to refer to a config file type by the value of the `type` key, for example, the above config would be considered an `ANIMAL_COLLECTION` config.