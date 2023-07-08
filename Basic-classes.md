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

#### Light and dark surface of the background color

We have included the variation in the color that we said in the Light and dark surface of the text for the background color as well, and you can change the color of each background depending on the degree you like from 1 to 10 or dark, just like the texts. Or adjust the light

for example:

    DARK:

    <span class="bg-color-ColorName-dark-1">ColorName text</span>|
    <span class="bg-color-ColorName-dark-2">ColorName text</span>|
    <span class="bg-color-ColorName-dark-3">ColorName text</span>|
    <span class="bg-color-ColorName-dark-4">ColorName text</span>|
    <span class="bg-color-ColorName-dark-5">ColorName text</span>|
    <span class="bg-color-ColorName-dark-6">ColorName text</span>|
    <span class="bg-color-ColorName-dark-7">ColorName text</span>|
    <span class="bg-color-ColorName-dark-8">ColorName text</span>|
    
    LIGHT:
    
    <span class="bg-color-ColorName-light-1">ColorName text</span>|
    <span class="bg-color-ColorName-light-2">ColorName text</span>|
    <span class="bg-color-ColorName-light-3">ColorName text</span>|
    <span class="bg-color-ColorName-light-4">ColorName text</span>|
    <span class="bg-color-ColorName-light-5">ColorName text</span>|
    <span class="bg-color-ColorName-light-6">ColorName text</span>|
    <span class="bg-color-ColorName-light-7">ColorName text</span>|
    <span class="bg-color-ColorName-light-8">ColorName text</span>|
    
> **Note:** In the nameColor section, write the name of the color you want (the selected color must be in the color palette that we introduced earlier).

#### Hover for background color and text color

While doing your projects, it may happen that you want to apply a hover feature to a text or something, so you should use the following two classes:

        <span class="txt-color-hover-NameColor-light-1">NameColor text</span>

        <span class="txt-color-hover-NameColor-dark-1">NameColor text</span>


        <span class="bg-color-hover-NameColor-light-1">NameColor text</span>
    
        <span class="bg-color-hover-NameColor-dark-1">NameColor text</span>

        <span class="bg-color-hover-NameColor">NameColor text</span>

> **Note:** The above is just an example and you can select and apply any color you want from the palette (example: `txt-color-hover -ColorName`) or use the different colors feature and choose light or dark and then the degree of that color (example: `txt-color-hover -ColorName-light-5`) apply what you want.

# utilitie Classes

#### Padding

We provide application classes for you, which are the first classes related to applying padding on your tags.
> **Note:** Please note that the grading of functional classes is from 1 to 8, so it has 8 different sizes.

Apply padding from all directions: p-Number
Example :

```
  <span class="bg-color-black txt-color-light p-3">Test Padding 3</span>
 ```


To apply padding to the left as well `p-l-Number` And for the right direction from `p-r-Number` and the up direction from `p-t-Number` and the down direction is not from `p-b-Nember` (pay attention to the examples).

```
 <span class="bg-color-black txt-color-light p-l-3">Test Padding left 3</span>
 <span class="bg-color-black txt-color-light p-r-5">Test Padding right 5</span>
<span class="bg-color-black txt-color-light p-t-4">Test Padding top 4</span>
 <span class="bg-color-black txt-color-light p-b-1">Test Padding buttom 1</span>
```

#### Margin

Apply margin from all directions: m-Number
Example :

```
  <span class="bg-color-black txt-color-light m-3">Test margin 3</span>
 ```


To apply margin to the left as well `m-l-Number` And for the right direction from `m-r-Number` and the up direction from `m-t-Number` and the down direction is not from `m-b-Nember` (pay attention to the examples).

```
 <span class="bg-color-black txt-color-light m-l-3">Test margin left 3</span>
 <span class="bg-color-black txt-color-light m-r-5">Test margin right 5</span>
<span class="bg-color-black txt-color-light m-t-4">Test margin top 4</span>
 <span class="bg-color-black txt-color-light m-b-1">Test margin buttom 1</span>
```

#### Opacity

To apply opacity, you must also use the `o-Number` class:

```
<h1 class="txt-blue-light-6 o-10">Text </h1>
<h1 class="txt-blue-light-6 o-20">Text </h1>
<h1 class="txt-blue-light-6 o-30">Text </h1>
<h1 class="txt-blue-light-6 o-40">Text </h1>
<h1 class="txt-blue-light-6 o-50">Text </h1>
<h1 class="txt-blue-light-6 o-60">Text </h1>
<h1 class="txt-blue-light-6 o-70">Text </h1>
<h1 class="txt-blue-light-6 o-80">Text </h1>
<h1 class="txt-blue-light-6 o-90">Text </h1>
<h1 class="txt-blue-light-6 o-100"> Text</h1>
```

#### Display

To apply Display, you must also use the `d-stateOf` class:

- "n" : none
- "b" : block
- "g" : grid
- "f" : flex
- "i" : inline
- "i-b" : inline-block

```
         <h1 class="txt-blue-light-6 d-n">Text</h1>
         <h1 class="txt-blue-light-6 d-b">Text</h1>
         <h1 class="txt-blue-light-6 d-g">Text</h1>
         <h1 class="txt-blue-light-6 d-f">Text</h1>
         <h1 class="txt-blue-light-6 d-i">Text</h1>
         <h1 class="txt-blue-light-6 d-i-b">Text</h1>
```

#### Border

To apply Border(border-width), you must also use the `b-w-Number` class:

```
         <h1 class="txt-blue-light-6 b-w-1">Text</h1>
``` 

And To apply Border Style(border-style), you must also use the `b-s-stateOf` class:

"none" : none
"solid" : solid
"dashed" : dashed 
"dotted" : dotted
"double" : double
"inset" : inset
"ridge" : ridge

```
         <h1 class="txt-blue-light-6 b-w-1 b-s-none">Text</h1>
         <h1 class="txt-blue-light-6 b-w-2 b-s-solid">Text</h1>
         <h1 class="txt-blue-light-6 b-w-3 b-s-dashed">Text</h1>
         <h1 class="txt-blue-light-6 b-w-4 b-s-dotted">Text</h1>
         <h1 class="txt-blue-light-6 b-w-5 b-s-double">Text</h1>
         <h1 class="txt-blue-light-6 b-w-6 b-s-inset">Text</h1>
         <h1 class="txt-blue-light-6 b-w-7 b-s-ridge">Text</h1>
         <h1 class="txt-blue-light-6 b-w-8 b-s-double">Text</h1>
``` 
for To apply Border radius(border-radius), you must also use the `b-r-stateOf` class:

- default
- none
- xs 
- sm
- lg
- full

```
         <h1 class="txt-blue-light-6 b-w-8 b-s-double b-r-default">Text</h1>
         <h1 class="txt-blue-light-6 b-w-4 b-s-dotted b-r-none">Text</h1>
         <h1 class="txt-blue-light-6 b-w-5 b-s-none b-r-xs">Text</h1>
         <h1 class="txt-blue-light-6 b-w-6 b-s-inset b-r-sm">Text</h1>
         <h1 class="txt-blue-light-6 b-w-7 b-s-ridge b-r-lg">Text</h1>
         <h1 class="txt-blue-light-6 b-w-7 b-s-solid b-r-full">Text</h1>
```

#### Font Size

To apply Font Size, you must also use the `f-s-stateOf` class:

- sm
- md
- lg
- xl
- xxl

```
    <h1 class="txt-blue-light-6 b-s-dotted b-c-blue b-w-8">Font sizes</h1>
    <a href="#" class="txt-color-primary f-s-sm">this is a tag a with font size sm</a><br>
    <a href="#" class="txt-color-primary f-s-md">this is a tag a with font size md</a><br>
    <a href="#" class="txt-color-primary f-s-lg">this is a tag a with font size lg</a><br>
    <a href="#" class="txt-color-primary f-s-xl">this is a tag a with font size xl</a><br>
    <a href="#" class="txt-color-primary f-s-xxl">this is a tag a with font size xxl</a><br>
```