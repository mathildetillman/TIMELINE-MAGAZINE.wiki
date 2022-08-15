This page explains how to styles and metadata your articles in a "standardized" manner so that the metadataviewer and all our styles will work with all our articles:)

## Recommended Order

1. Find articles and create the HTML documents
2. Add the CSS
3. Add the metadata

The metadata annotations make the document very messy so it is easiest to do the styling first. 

## 1. Find articles and create the HTML document + 2. Add CSS

Create a new file for each document in the root folder. Add the images in the "_img_" folder. It is a bit messy system at the moment, sorry.

For an example of how your article should look, check the "_American Icon.html_" file in the "_articles_" folder and follow the same structure. This folder just contains the old versions of my articles for examples.

Generally, I try to use the HTML elements to add styles wherever possible. But some classes had to be added:

* `articleContainer` - Class of a div that wraps around the entire article. 

* `info` - Class of a div that contains a p with author and date of publication.

* `contentContainer` - Class of a div that wraps around the main content (everything but the title and info).

* `quotePerson` - Class of a p that contains person who made a quote.

These are the classes I used, please follow the same names for these. If you need more, feel free to add them if necessary. 

## 3. Add the metadata

For an example of how your article should look after adding the metadata, check the "_American Icon.html_" file in the root folder and follow the same structure. Adding the annotations is a bit time consuming.

Our metadataviewer consists of two sections:

1. Infobox. Contains title, author, publishing date, and subject (topic). These have to be added to the `<head>` tag like so:

```
<head>
    <meta name="title" content="American Icon - Faith Ringgold at the New Museum"/>
    <meta name="author" content="Jennifer S. Musawwir" />
    <meta name="published" content="2020-04-04" />
    <meta name="subject" content="Faith Ringold" />
</head>
```
![image](https://user-images.githubusercontent.com/36053435/184675658-2e706357-6445-40e1-ba1e-215347366fe1.png)

2. Named Entities. People, places, events and concepts of the article.
