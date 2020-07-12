# D-PUB: a Datapoietic, File Based, Publication Engine

_**You might want to start with the [[A 5 minutes tutorial|A 5 minutes tutorial]]**_

## Datapoiesis and D-PUB

[Datapoiesis](https://datapoiesis.com/home/) is a project which investigates "data and Artificial Intelligence to create objects and experiences that help human beings and their societies to perceive and comprehend the complex phenomena of our globalized world, and to use these understandings to promote positive change".

This approach is replicated in each part of the project.

For example, **publications** are a complex phenomenon, which is subject to forms of analsys that can be cultural, communicational, narrative etc.

For this, we have started to find ways in which data and computation can help us analyze publications, and to include the analysis into the publication, to promote the idea of advanced, non reductionist ways for comprehension, understanding and knowledge about complex phenomena.

This small, lighweight, file based CMS (Content Management System) was created for this.

# The idea

The idea behind **D-PUB** is simple.

We wanted to create a simple way to edit and publish multi-section online publications that can be seen from two points of view:

1. the point of view of the publication's content (the sections, texts, images etc), and
2. the publication seen as **DATA**, with which we can use computation to process it and interpret its content, and visualize it to promote other forms of understanding of the publication itself

For this, these will be peculiar publications, which have a **Datapoietic Mode**, which can be turned on or off.

Just like publications in a foreign language with the text translated into your another one, the Datapoietic mode allows you to experience and understand the text/images/etc in multiple ways.

# How does it work

**The CMS is file based.** This means that there is no database, and the content is stored in files using a simple format (below).

This means that there is no server side: everything happens in the client side, in your browser. This is very convenient because the **D-Pub CMS has no dependencies**: you can just drop it in a folder on your web server and it just works, without the need to install anything else.

The application is written in Javascript, and executes in your browser. Everything is standard HTML and CSS, which you can customize however you please.

We are currently using:

* [JQuery](https://jquery.com/)
* [D3](https://d3js.org/)
* [Showdown](http://showdownjs.com/)
* [Chocolat](http://chocolat.insipi.de/)

The CMS comes with a readymade complete publication ([you can browse it here](https://he-r.it/datapoiesispub/)), so that you can play around with it.

## Publication Structure

It all happens inside the standard _index.html_ file, which calls the _script.js_ file in the _js_ subfolder. The _style.css_ file can be freely modified to customize appearance.

The publication structure is found in the _**publication.json**_ file in the [_data_](https://github.com/xdxdVSxdxd/DatapoiesisPub/blob/master/data/publication.json) subfolder, that can be edited to assemble your publication.

_publication.json_ is a file in standart [JSON](https://en.wikipedia.org/wiki/JSON) format that contains a _JSON Object_.

A JSON Object is a thing that starts with a _{_ and ends with a _}_, that contains a series of properties in the format of comma separated lists of

`property_name: [value of the property]`

where _[value of the property]_ can be a simple thing such as a number or a string, or another JSON value, such as another JSON Object or an array of JSON Objects:

```JSON
[
    JSON_Object,
    JSON_Object,
    ...
    JSON_Object
]
```

## the _publication.json_ file

The _publication.json_ is composed like this:

```JSON
{
    "configuration": {
		"title": "This is the title of your publication",
		"subtitle": "this is the publication's subtitle",
		"coverimage": "images/cover.jpg"
    },
    "sections": [
        list of Section objects
    ]
}
```

In the _configuration_ property we can set

* the publication's title
* the publication's subtitle
* the cover image URL

**_NOTE ABOUT URLs_**: here and elsewhere, the urls can be from anywhere, both local to your server, and anywhere on the Internet. They are relative to the *index.html* file and, when they are absolute, remember to start them with the *http://* or *https://* prefix as required.

**_Other note about URLs_**: if you have some absolute URLs from other websites, remember to 1) licence and give credit, and 2) some websites do not allow their contents (for example: images) to be linked from other websites, therefore you must take [HTTP CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)into account.

The _sections_ property contains an array of _Section JSON objects_, each of which has the following format:

```JSON
{
    "title": "the title of the section",
    "datafile": "URL of a markdown file that contains the body of the section",
    "sections": [
        Section objects describind the sub-sections
    ]
}
```

Let's go through them:

* **title**: a string with the title of the section
* **datafile**: _(optional)_: a string with the URL of a markdown file (we are using the [Showdown's Markdown syntax](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax) ), absolute or relative to the **index.html** file.
* **sections**: _(optional)_: a JSON array containing _Section JSON obects_ of the subsections

For example, these are all perfectly valid _Section JSON obects_:

```JSON
{
    "title": "Introduction",
    "datafile": "sections/Indtroduction.txt"
}
```

```JSON
{
    "title": "The Beginning",
}
```

```JSON
{
    "title": "Section 1",
    "datafile": "sections/Introduction_for_section_1.txt",
    "sections": [
    	{
    		"title": "1.1 A mysterious title",
    		"datafile": "sections/somemarkdownfile.txt",
    	},
    	{
    		"title": "1.2 Another mysterious title",
    		"datafile": "sections/someothermarkdownfile.txt",
    	}
    ]
}
```

```JSON
{
    "title": "Introduction",
    "datafile": "https://somedomain.comm/sections/amarkdownfile.txt"
}
```

## The content in the Sections' data files

The content in the Sections' data files follows the [Showdown's Markdown syntax](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax) which is very similar to Wikipedia and GitHub's syntax.

Note that also in the case of the markdown files, the URLs are indicated as absolute, or as _relative to the index.html file _in the main folder.


***



# Some details for developers

**NOTE:** this information below is of interest mainly to developers and desginers who wish to extend the functionalities of D-PUB.

The main files to interact with to customize and develop thin simple platform are:

* [index.html](https://github.com/xdxdVSxdxd/DatapoiesisPub/blob/master/index.html)
* [css/style.css](https://github.com/xdxdVSxdxd/DatapoiesisPub/blob/master/css/style.css)
* [js/script.js](https://github.com/xdxdVSxdxd/DatapoiesisPub/blob/master/js/script.js)

## HTML

The current HTML contains all the things that are needed to make the CMS work. You can move them around, add as many as you like, but if you remove some you might find that things may stop working, as there may be some code that references it. It might help to look at the JavaScript console log to see which errors you are getting. For example, if you are getting an some error at a line of code which contains something like

```javascript
$("#next").click(function(){ ....
```

it may be that you have removed or changed in some way the

```HTML
<div id="next"></div>
```

element in the HTML file, which is used for navigation, to proceed to the next section.

In general, the HTML contains 4 main areas, marked by specific ID attributes:

* **cover**: it's where the cover goes
* **toc**: it's where the Table of Content goes
* **content**: it's where the sections' content goes
* **datapoiesis**: it's where the Datapoietic visualization mode goes

You will find that the HTML is intually very empty: that's because it gets loaded into the page based on the content of the _data/publication.json_ file.

## CSS

This is really straightforward: this the CSS file which contains the CSS rules to modify the appearance of the publication.

## JavaScript

The [js/script.js](https://github.com/xdxdVSxdxd/DatapoiesisPub/blob/master/js/script.js) is the heart of the **D-PUB** CMS: it's where the magic happens.

Below are the descriptions of the principal functions:

* `$(document).ready(function () {` statement: it's JQuery's entry point: you should put in here the things you want executed as soon ad the HTML page skeleton gets loaded
* `function loadPublication()`: loads the publication.json file and starts the building of the publication according to its contents
* `function linearize(section)`: transforms the nested, recursive hierarchy of the sections into a flat, linear one, which is useful for next/prev type interactions
* `function addPrevNext()` and `function addPN(section,k)`: use the `linearize(section)` function to add the object references to each sections about the sections that come before/after it
*  `function afterBuild()`: invokes after assembling the publication, to create and activate the interface elements which depend on having loaded and prepared the publication
* `function showTocFromCover()`, `function showContentFromToc()`, `function showTocFromContent()`, `function showDatapoiesisFromContent()`, `function showContentFromDatapoiesis()`: transitions from one section to the other
* `function buildPublication()`: starts the assemblage of the publication based on the content of the **pubication.json** file
* `function makeIndex(contenthook)`: prepares the the ToC (Table of Content) in the _contenthook_ HTML element selected with d3 (eg: `d3.select("#toc_padded")`)
* `function processindexlevel(sections,container)`: the recursive function which lays out the sections and all their subsections into the HTML element selected with d3; it is used both in the preparation of the full ToC and at the bottom of the sections, to prepare the navigation to the subsections they might have
* `function loadSectionInContent(ns)`: prepares the loading of the content panel to load the content of the **ns** section (prepares interface elements etc; then calls `loadcontentindiv` function to actually load it
* `function addlabeltoimages()`: in the markdown files, whatever is found in the _title_ attribute of the images is added to the HTML as a _span_ element to contain it as a label, which can be styles through the CSS, using  the class _imagelabel_; this function also adds a link element to the sections' images, to prepare them to be visualized in a lighbox and as a section image gallery (we're using [Chocolat](http://chocolat.insipi.de/#download) for this)
* `function loadcontentindiv(divid,urlo)`: loads the markdown file found at **urlo**, transforms it into HTML using [Showdown's Markdown syntax](http://showdownjs.com/) and loads into the HTML element referenced in **divid**
* `function compute()`: this function is called when the **datapoietic mode** is invoked from the interface [see below]

## Datapoietic Mode

Out-of-the-box, when you invoke the **datapoietic mode** from a section by clicking the  **D icon** up top:

* the text of the section itself is used as data
* it is cleaned using the _stopwords_ files which can be found in the _assets_ folder (in the language contained in the _language_ variable in the javascript
* is processes, to understand which words are related with which other words, obtaining a _graph_ network structure, with _nodes_ and _links_
* this hierarchical data structure is visualized using a [force-directed graph layout using D3](https://github.com/d3/d3-force)

Describing the way in which the visualization is built is well beyond the scope of these instructions, and there are many tutorials online.

Here, we wish to highlght the fact that the **compute()** function if the entry point that is activated do display the datapoietic interpretation of the text.

If in the **compute()** function you use the content of the publication, eventually mixing it with other data, to draw a visualization or other interactive experience, and you output this visualization into the `<div id="graph"></div>` HTML element, it will be correctly shown in the experience.
