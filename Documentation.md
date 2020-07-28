## Templates
Template is a plain text file, but with special syntax and extension ``` *.tmpreg ```. To use some template, copy it to directory ``` templates ```, which is located in the same folder as the program (EXE-file).
Then run **RegFileMaker** and click the button *Create from template*. In opened list you can see added template.

## Your own "tmpreg"
To create your own template, follow these steps:
1. Create plain text file with extension ```tmpreg```.
2. Write data in it, according to this scheme:
```
name=Name of your template
version=version.of.your.template
rfm_version=regfilemaker.version

.begin_of_description
Description of your template
.end_of_description

.begin_of_vars]
1=element_type;Identifier
.end_of_vars
type=usertext

.begin_of_translations
Identifier:
Rus.lang=Пояснение для элемента, переведённое на Русский язык
Eng.lang=Explanation for the item, translated into English
.end_of_translations

.begin_of_main
Windows Registry Editor Version 5.00

commands...
.end_of_main

```
3. Read [next section](#template-syntax).

## Template Syntax
