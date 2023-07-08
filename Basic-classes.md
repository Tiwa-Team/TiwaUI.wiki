# Colors

In this section, we introduce you to h colors in the framework.

 The main colors of this framework that are used in components and... are:

#### Colors Utility
- primary : #326dee
- secondary : #1ac888
- error : #d32752
- info : #f6c31c
- light : #fff
- dark : #333
- success : #74f800

#### Colors Palette
   - "dark" : #333
   - "light" : #fff
   - "primary" : #326dee
   - "secondary" : #1ac888
   - "error" : #b31039
   - "info" : #f6c31c
   - "success": #4ea700
   - "purple" : #9a12da
   - "pink" : #f9957f
   - "blue" : #1919e6
   - "red" : #e61919
   - "yellow" : #f4c464
   - "black" : #000
   - "white" : white
   - "gray" : #808080
   - "green" : #19e635
   - "orange" : #ffa600

# Text

#### Text Color
Now that you are familiar with the predefined colors of the framework, let's go to the subject of texts
You definitely deal with texts a lot during your projects.
For this reason, we have provided classes for you to give your texts the styles you want.
For example, you can use the ‍‍‍‍‍```txt-color-nameColor``` class to change the color of your text.

> **Note:** In the nameColor section, write the name of the color you want (the selected color must be in the color palette that we introduced earlier).

Examples:


    <span class="txt-color-black">black text</span>|
    <span class="txt-color-yellow">yellow text</span>|
    <span class="txt-color-primary">primary text</span>|
    <span class="txt-color-green">green text</span>| 
    <span class="txt-color-dark">dark text</span>|
    <span class="txt-color-secondary">secondary text</span>|
    <span class="txt-color-success">success text</span>|
    <span class="txt-color-light">light text</span>|
    <span class="txt-color-orange">orange text</span>|
    <span class="txt-color-blue">blue text</span>|
    <span class="txt-color-pink">pink text</span>|
    <span class="txt-color-purple">purple text</span>|
    <span class="txt-color-error">error text</span>|
    <span class="txt-color-info">info text</span>|
    <span class="txt-color-red">red text</span>|
    <span class="txt-color-white">white text</span>|

#### Light and dark surface of the text
But wait, that's not the whole story!!
We have definitely thought that you need a variety of colors, so we divided each color into two categories, dark and light, and placed 10 modes of the same color in each category.

Example:

    DARK:

    <span class="txt-color-NameColor-dark-1">NameColor text</span>|
    <span class="txt-color-NameColor-dark-2">NameColor text</span>|
    <span class="txt-color-NameColor-dark-3">NameColor text</span>|
    <span class="txt-color-NameColor-dark-4">NameColor text</span>|
    <span class="txt-color-NameColor-dark-5">NameColor text</span>|
    <span class="txt-color-NameColor-dark-6">NameColor text</span>|
    <span class="txt-color-NameColor-dark-7">NameColor text</span>|
    <span class="txt-color-NameColor-dark-8">NameColor text</span>|

    LIGHT:

    <span class="txt-color-NameColor-light-1">NameColor text</span>|
    <span class="txt-color-NameColor-light-2">NameColor text</span>|
    <span class="txt-color-NameColor-light-3">NameColor text</span>|
    <span class="txt-color-NameColor-light-4">NameColor text</span>|
    <span class="txt-color-NameColor-light-5">NameColor text</span>|
    <span class="txt-color-NameColor-light-6">NameColor text</span>|
    <span class="txt-color-NameColor-light-7">NameColor text</span>|
    <span class="txt-color-NameColor-light-8">NameColor text</span>|

> **Note:** In the nameColor section, write the name of the color you want (the selected color must be in the color palette that we introduced earlier).


#### Background Color

Another class we provide you with is the bg-color-ColorName class, which changes the background color of your text.
You can also use it for divs and...
 
for example:

    <span class="bg-color-black txt-color-light">black text</span>|
    <span class="bg-color-yellow txt-color-light">yellow text</span>|
    <span class="bg-color-primary txt-color-light">primary text</span>|
    <span class="bg-color-green txt-color-light">green text</span>| 
    <span class="bg-color-dark txt-color-light">dark text</span>|
    <span class="bg-color-secondary txt-color-light">secondary text</span>|
    <span class="bg-color-success txt-color-light">success text</span>|
    <span class="bg-color-light txt-color-dark">light text</span>|
    <span class="bg-color-orange txt-color-light">orange text</span>|
    <span class="bg-color-blue txt-color-light">blue text</span>|
    <span class="bg-color-pink txt-color-light">pink text</span>|
    <span class="bg-color-purple txt-color-light">purple text</span>|
    <span class="bg-color-error txt-color-light">error text</span>|
    <span class="bg-color-info txt-color-light">info text</span>|
    <span class="bg-color-red txt-color-light">red text</span>|
    <span class="bg-color-white txt-color-dark">white text</span>|

> **Note:** Be careful, after using the bg class, you must also determine the color of the text itself, because if you leave a dark background and the color of the text is also dark, you will face problems.