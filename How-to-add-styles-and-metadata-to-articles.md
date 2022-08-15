This page explains how to add styles and metadata to your articles in a "standardized" manner so that the metadataviewer and all our styles will work with all our articles:)

## Recommended Order

1. Find articles and create the HTML documents
2. Add the CSS
3. Add the metadata

The metadata annotations make the document very messy so it is easiest to do the styling first. 

## 1. Find articles and create the HTML document + 2. Add CSS

Create a new file for each document in the root folder. Add the images in the "_img_" folder. It is a bit messy system at the moment, sorry.
To display the articles for your issue you need to go to **articles.js** and add the file names in the list in line 2/line 3.

Create a CSS file for each style in the "_styles_" folder.

For an example of how your article should look, check the "_American Icon.html_" file in the "_articles_" folder and follow the same structure. This folder just contains the old versions of my articles for examples.

Generally, I try to use the HTML elements to add styles wherever possible. But some classes had to be added:

* `articleContainer` - Class of a div that wraps around the entire article. 

* `info` - Class of a div that contains a p with author and date of publication.

* `contentContainer` - Class of a div that wraps around the main content (everything but the title and info).

* `quotePerson` - Class of a p that contains person who made a quote.

These are the classes I used, please follow the same names for these. If you need more, feel free to add them if necessary. 

Tell me when you are done with the styling and I will add the buttons so we can use your styles.

## 3. Add the metadata

Go to **issues** -> **Issue number 3 - Art** to see how the metadataviewer functions.

For an example of how your article should look after adding the metadata, check the "_American Icon.html_" file in the root folder and follow the same structure.

Our metadataviewer consists of two sections:

1. **Infobox**. Contains title, author, publishing date, and subject (topic). These have to be added to the `<head>` tag like so:

```
<head>
    <meta name="title" content="American Icon - Faith Ringgold at the New Museum"/>
    <meta name="author" content="Jennifer S. Musawwir" />
    <meta name="published" content="2020-04-04" />
    <meta name="subject" content="Faith Ringold" />
</head>
```

2. **Named Entities**. All people, places, events, and concepts of the article. Adding the annotations is a bit time-consuming... For each entity add a `<span>` element around it using this general structure:

```
 <span
          id="PersonMcperson"
          class="mention person"
          about="PersonMcperson"
          data-label="Person Mcperson"
          >Person Mcperson</span
        >
```

Specific example:

```
 <span
          id="FaithRinggold"
          class="mention person"
          about="FaithRinggold"
          data-label="Faith Ringgold"
          >Faith Ringgold</span
        >
```

**id** - Should only be added the FIRST time the entity is mentioned. For the remaining mentions of the same entity drop the id attribute. No spaces allowed. Use camelcase. Is used to scroll to the mention when clicking in the metadataviewer.

**class** - should always be "mention _type of entity_". So either "mention person", "mention place", "mention event", or "mention concept". Used to fetch all entities and display them in the correct category in the metadataviewer + styling.

**about** - Same as id: No spaces allowed. Use camelcase. Used to search in the document.

**data-label** - Use spaces. Used to list the entity in the metadataviewer.


***


Please follow this structure carefully so that everything will work smooth together, thanks:))

