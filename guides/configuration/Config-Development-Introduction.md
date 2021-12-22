This section goes over some general information, and the basic setup preceding actual config pack development, including a basic overview of how Terra works and the process of setting up an appropriate development workspace. ([Unsure what a Config Pack is?](./Config-Packs))

# How Terra Works as a Platform

Terra consists of several parts that facilitate world generation:

- **A Voxel World Generation API** - The base framework for world generation.

- **An Addon Loader** - Allows for loading addons, which integrate the API to provide functionality.

- **Core Addons** - A suite of addons that provides standard functionality to Terra.

- **Configuration Packs** - A collection of configuration files that utilize addons in order to define a world generator.

- **Platform Implementations** - The layer between the platform (such as Bukkit or Fabric) and the API. Platform implementations typically package the API, addon loader, core addons, and a default configuration pack together to work as one cohesive unit.

The majority of Terra's functionality comes from addons, as without them Terra wouldn't do much. This is similar to how mod loaders like Fabric and Forge won't do much without any mods installed. As a config developer, you will only have to worry about the utilization of addons via configuration.

# Configuration Files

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

The main concept to understand is that of **data types** or simply **types**. Types tell us *how data should be defined*, *what is expected of that data to contain*, and *how that data will be used*. Typically when writing configs the data type will be inferred, but in many cases you will need to explicitly tell Terra what type you want to use.

Config files consist of a single type, which we will call a **top level type** - For example, we can create a new config file in YAML that consists of a type called an **integer**. Integers represent whole numbers and as such, are written as whole numbers. Here is a config written in YAML where the *top level type* is an *integer*:
```yaml
42
```

Another simple type is a **string**. Strings can be thought of simply as text:

```yaml
This is a config of type string.
```

By themselves, integers and strings aren't too useful, until we start assigning labels to them. We can do that using a type called a **map**.

A map is a collection of data (of any type), referred to individually as **values**, where each **value** in the collection is labelled by another piece of data called a **key**. A key and a value together are called a **key-value pair**.

In YAML, a map is typically defined by writing the key (usually a string), proceeded immediately by a colon and a space `: ` which is finally proceeded by the value. Here we will make a new config where the *top level type* is a *map*:

```yaml
this is a key: this is a value
```
Since maps are *collections* of data, we can list multiple key value pairs like so:

```yaml
integer: 42
string: Here is some text.
```

For generic maps, values can be any type, meaning you can nest *maps inside other maps*.

For simple data types like integers and strings it is clear which key corresponds to which value, as they are typically contained on the same line, but maps may span multiple lines, so we need a way of signifying which map belongs where. In YAML, we can signify this kind of relationship via *indentation* - which is simply how many spaces come before the key one a line. In YAML, we conventionally, use two spaces to indicate 'one level' of indentation.

Here is a demonstration of nesting, where we have a map being used as a value of our top level map:

```yaml
parent key:
  child key: value
  sibling key: another value
```

You can see that the map containing `child key` and `sibling key` is indented by two spaces, and is defined under the `parent key` key, signifying that it belongs to that key.

In addition to maps, we can also use **lists** to indicate a collection of data. Lists differ from maps in that each **item** in a list is not given a unique key, but is instead identified by it's position as defined in the list.

In YAML, lists are denoted by prefixing data with dashes `-` of the same indentation like so:

```yaml
- A string
- Another string
- The final string
```

### Data Structures

We can combine these different data types to represent complex data structures, here is an example representing a shopping list, and some appointments:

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

In this example, our top level data type is a *map*, which contains two keys `shopping-list` and `appointments`. The value of both keys are *lists*, where each *item* in each list contains a *map*.

### Referencing a Config Key

When referring to keys nested inside maps, we use a combination of the parent key(s) separated by dots `.` to identify the desired key. For example in the following config, the key `animals.elephant.color` has the value `grey`:

```yaml
description: A collection of Australian animals.
animals:
  koala:
    color: grey
    legs: 4
  kangaroo:
    color: brown
    legs: 2
```

### Template Types

Most configurations follow what we will call a **template**. Templates are data types  created by Terra which define how the contained data is structured. All templates are based on maps, and as such determine what keys should be defined within the template.

Using the example config above, we could say that the values of both `animals.elephant` and `animals.kangaroo` are of type `AnimalTemplate`. The `AnimalTemplate` type would specify that a key called `color` must be included with a value of type `string`, and that a key called `legs` must be included with a value of type `integer`. We can then document `AnimalTemplate` like so:

---

#### `AnimalTemplate`

Defines the attributes of an animal.

###### REQUIRED KEYS

`color`: String

- The color of the animal.

`legs`: Integer

- How many legs the animal has.

---

We could also say that the template type of the **entire config** is that of an `AnimalCollectionTemplate`, where the value of `animals` is a map where all the values must be of type `AnimalTemplate`.

The documentation of `AnimalCollectionTemplate` may look like this:

---

#### `AnimalCollectionTemplate`

A collection of animals.

###### REQUIRED KEYS

`animals`: Map of [AnimalTemplate](#AnimalTemplate)s

> The collection of animals. The key name specifies the name of the animal.

###### OPTIONAL KEYS

`description`: String

> A description of the collection.

---

### Config Types

To distinguish between config files and what their purposes are, we employ a standard way of specifying the top level type, via the `type` key. This indicates what kind of [template](#Template-Types) the config will follow. Reusing the example config from above, we can indicate that the config will be of type `AnimalCollectionTemplate` by adding a `type` key to the top level map like so:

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

### Terminology



Key - The name of a parameter.

Config Key - The name of a paramter specific to a config type.

### Setting Up Your Test Environment

Before beginning development on a new pack, you will need a suitable server or client to test with. We recommend using a
[Fabric](https://fabricmc.net/) client to develop config packs on, however this choice is up to you. You can refer to
the [Quick Start Guide](./Quick-Start-Guide) to find instructions for each platform on how to get Terra up and running.

```diff
! Do not follow the the rest of this guide on any live production environment !
```

#### Accessing Console

Once you have Terra running on your platform of choice, you should ensure you have access to your console. This will be
dependent on the platform you're running Terra on, as well as the launcher or wrapper you start it from. We won't be
covering how to find the console on every platform as that is outside the scope of this guide.

<details>
<summary><u>Mojang Minecraft Launcher</u></summary>

1. Start the launcher and navigate to the settings page by clicking on this button in the bottom left:

    <img src="images/pack-dev/mojang-launcher/settings.png">

2. Enable displaying the output log on game startup here:

    <img src="images/pack-dev/mojang-launcher/open_output_log.png">

3. A window with the console log will now open when you start Minecraft.

</details>

<details>

<summary><u>MultiMC Launcher</u></summary>

1. Open up the MultiMC settings window

2. Enable console log display on launch:

    <img src="images/pack-dev/multimc-launcher/settings_enable_console.png">

3. A window with the console log will now open when you start Minecraft.

</details>

### Picking a Text Editor

When developing config packs, a text editor will be the main tool you'll use, so it's important that you use a suitable
one for the job. You're free to use any text editor you're comfortable with, but we *highly* suggest using one with the
following features:

<details>

<summary><u>YAML Syntax Highlighting</u></summary><br>

> Having syntax highlighting in a text editor will make understanding and writing configs much easer, as you will be
> able to tell at a glance how things are structured. To emphasize the point, here is a comparison of a config with and
> without syntax highlighting:
>
> `Syntax Highlighting | No Syntax Highlighting`
>
> <img src="images/pack-dev/editor/yaml_syntax_highlighting_comparison.png" width="75%">

</details>

<details>

<summary><u>Built In File Explorer</u></summary><br>

> Using a text editor which lets you open entire folders as projects rather than just individual files will make pack
> development more streamlined and convenient. The ability to quickly swap between configs, view your pack hierarchy at
> a glance, and manage subdirectories within your text editor is a must if you want to get things done conveniently.
> This will save you plenty of time not having to manage both an external file explorer on top of text editor tabs and
> or instances.
>
> <img src="images/pack-dev/editor/file_explorer.png" width="40%">

</details>

#### Recommended Editors

- [**VSCode**](https://code.visualstudio.com/)

- [**IntelliJ IDEA Community Edition**](https://www.jetbrains.com/idea/download/)

### Locating the Terra Directory

You will need to know where the Terra directory is located, as this will be where all the files relevant to config
development go. This is dependent on platform:

- Fabric - `/config/Terra/`

- Bukkit - `/plugins/Terra`

Within this directory are two subdirectories:

- `packs` - Contains all your installed config packs. By default, Terra will come pre-installed with a config pack under 
  the file name `default.zip`.

- `addons` - Contains all your installed addons. Similarly to the default pack, Terra will also come pre-installed with 
  a set of *Core Addons*, which are modular components that make up the majority of Terra's functionality.

### Beginning Config Development

From this point on, you have the option of either beginning a new pack from scratch, or modifying an existing pack:

#### [Creating a New Pack From Scratch](./Creating-a-Pack)

> Starting from nothing is a great way to understand what every part of the process entails. You will learn how each
> part of config development connects together to construct a fully fledged world generator. If you want to make
> something totally unique and personalized to your exact spec or just want to learn how packs work, we recommend
> following this guide.

<br>

#### [Modifying an Existing Pack](./Modifying-a-Pack)

> Making changes to an existing pack is a more hands off approach where most of the heavy lifting has been done for you,
> great for if you just want to tweak a couple small details here and there. This guide won't explain as much as the
> 'from scratch' guide, so if you're having difficulties understanding what things do, we recommend following that in
> addition to this guide.
