# A Datapoietic, File Based, Publication Engine

[Datapoiesis](https://datapoiesis.com/home/) is a project which investigates "data and Artificial Intelligence to create objects and experiences that help human beings and their societies to perceive and comprehend the complex phenomena of our globalized world, and to use these understandings to promote positive change".

This approach is replicated in each part of the project.

For example, **publications** are a complex phenomenon, which is subject to forms of analsys that can be cultural, communicational, narrative etc.

For this, we have started to find ways in which data and computation can help us analyze publications, and to include the analysis into the publication, to promote the idea of advanced, non reductionist ways for comprehension, understanding and knowledge about complex phenomena.

This small, lighweight, file based CMS (Content Management System) was created for this.

# The idea

The idea is simple.

We wanted to create a simple way to edit and publish multi-section online publications that can be seen from two points of view:

1. the point of view of the publication's content (the sections, texts, images etc), and
2. the publication seen as **DATA**, with which we can use computation to process it and interpret its content, and visualize it to promote other forms of understanding of the publication itself

For this, these will be peculiar publications, which have a **Datapoietic Mode**, which can be turned on or off.

Just like publications in a foreign language with the text translated into your another one, the Datapoietic mode allows you to experience and understand the text/images/etc in multiple ways.

# How does it work

**The CMS is file based.** This means that there is no database, and the content is stored in files using a simple format (below).

This means that there is no server side: everything happens in the client side, in your browser. This is very convenient because the **Datapoietic CMS has no dependencies**: you can just drop it in a folder on your web server and it just works, without the need to install anything else.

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

_**NOTE ABOUT URLs**: the urls here and elsewhere can be from anywhere, both local to your server, and anywhere on the Internet. They are relative to the *index.html* file and, when they are absolute, remember to start them with the *http://* or *https://* prefix as required. _

