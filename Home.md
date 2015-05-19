# New Appearances Salon Wiki

This is the official Wiki for the New Appearances Salon site overhaul project.  This will be the central documentation for all features and high level descriptions

## Project Purpose

The original New Appearances Salon website is absolutely horrendous.  This project's goal is to overhaul it so that it can be updated easily and cleanly.  
We also want to try to make it look pretty, show more information, teach ourselves new technologies, and once the business site is completed, try to replace some of the current systems we use.

##Guides
* [Getting Setup](Guides/GettingSetup.md)
* [Wiki Contribution](Guides/Wiki.md)
* [Utilized Technologies](Guides/Technologies.md)

##Django Applications
* [Base](Apps/Base.md)
* [Contact](Apps/Contact.md)
* [Home](Apps/HomePage.md)
* [Hours](Apps/Hours.md)
* [Location](Apps/Location.md)
* [Products](Apps/Products.md)
* [Services](Apps/Services.md)

## Development
* [Documentation Standards](Development/Documentation.md)
* [Tools](Development/Tools.md)

## Adding Wiki Content

To add to the wiki, clone the following repo, change or add whatever you need to and push your changes up

```
$ git clone https://<your username>@bitbucket.org/philsim7/newappearances.git/wiki
```


## Syntax highlighting


You can highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/
