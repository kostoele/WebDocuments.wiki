# TODO LIST
##  ISSUES [Points lost]
_**`#READYYY`**_ No SVG file
The logo was not converted to SVG as requested by the customer and in the assignment description. Instead the group embedded the PNG into a SVG specification. Moreover, the SVG specification was embedded in the HTML files instead of creating a separate file for this purpose.

_**`#READYYY`**_ No approval requested
The developers did not prepare a prototype and requested the approval from the customer.

- Headings and sub headings font
The headings and sub headings do not use the Cardo font as requested by the customer and the developers did not discuss this change with the customer.

- Adaptive design
  1. Buttons on the left side bar do not scale correctly when resizing the window.
_**`#READYYY`**_ The images in the "Text tutorials" do not adapt to window resize.
_**`#READYYY`**_ Videos exceed the window height in "Video tutorials"

- HTML validation error
All HTML page failed the validation check

_**`#READYYY`**_ CSS validation error
Testgrid.css
27 html Parse Error --maxWidth: 1284px;
28 html Parse Error --minWidth: 1000px;
34 Parse Error [: hidden; scroll-behavior: smooth; } .articleArt]

- Wrong image files
Some images are not uploaded generating an error because their name was probably wrongly typed. For example, "hand3.jpg" in the index.html file that I suppose it should be "hande.jpg" according to the name pattern the group used.

- Wrong use of `<form> `element in several places as the correct element would be `<div>`

- Instead of use `"<br><br><br><br><br><br>"`, the group should use some alignment instruction to centralized the text on imprint.html

- Unnecessary use of <div></div> in several HTML files. For instance, inside the <header> element. The group is using these elements to define the layout of the elements in the webpage, but they should use CSS instructions instead.

- Incorrect use of heading elements to change font-size of the text. For example, in the imprint.html <h3> was used to increase the size of the names of the developers.

_**`#READYYY`**_ No XML files
The group is not handling any XML file. In the store.html there is a wrong <xml> element pointing to a nonexisting "nachricht01_17.xml" file and the data is hard-coded in the HTML file using the <table> element. The same approach was used in the "offer&search.html".

- Embedded CSS in HTML
Excessive use of CSS style definition in the HTML file. The existence of CSS and HTML is exactly to promote a better division between content (HTML) and layout (CSS).
IMPROVEMENTS [No points lost]

_**`#READYYY`**_ The `<title> `content in the` <head> `element is wrong in several HTML files

_**`#READYYY`**_ - There are too many classes defined in the elements that are not defined in the CSS file and they could be removed from the HTML elements.

_**`#READYYY`**__ Unnecessary use of`
  ``"<?xml version="1.0" encoding="UTF-8"?>``
  ``<!DOCTYPE html``
          ``PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"``
          ``"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">"``
`at the top of all HTML files.`

_**`#READYYY`**_ - HTML and CSS not well indented making it difficult to read and identify possible mistakes



# A. Make your website accessible
Implement the accessibility requirements explained in the lecture, i.e.

* _**`#OK`**_ No frames and no table layouts.
* _**`#Ok bis auf Musik/Video`**_Pages must also be readable without CSS.
* _**`#READYYY`**_ Provide a breadcrumb navigation.
* _**`#inArbeit`**_ The font size must be scalable.
* _**`#Ok`**_ For emphasizing elements, do not only use color
* The foreground and background colors must contrast sufficiently with each other (and must not combine red with green or blue with green).
* _**`#Ok`**_ Don't use white font color with a dark background color.
* _**`#READYYY`**_ Provide a monochromatic alternate stylesheet.
`* Provide textual alternatives for non-textual content.`
`* Define access keys for important navigation options (using the accesskey attribute).`
* Enumerate all navigation options with the tabindex attribute to allow selecting them with the tab key.

Validate your website with the following accessibility validator:
# `Cynthia:[http://www.cynthiasays.com/]`

# B. Add semantic annotations
... using RDFa Lite with the vocabularies of schema.org, Dublin Core and Creative Commons. This means that you have to annotate

content about entities supported by schema.org, such as people, events, music, video, etc., with the help of the corresponding schema.org entity types;
the metadata of your webpages (author, creation date, etc.) with the help of the corresponding Dublin Core properties; and
Creative Commons license information with the help of the corresponding Creative Commons classes and properties.
Test your annotations with Google's structured data testing tool.

# C. Improve your site with JavaScript
Choose one of the following projects:

Implement an adaptive main navigation menu, e.g., based on the technique described in this article, or, even better, based on prioritizing menu items as discussed in The Priority+ Navigation Pattern and implemented in PriorityNavigation.js.


_**`#READYYY`**_Add a composite animation to one (or more) of your web pages, Using the Web Animation API.
***

# Deutsch:

Aufgabe 2c
Projektzuordnung 2c: Verbessern Sie Ihre Website

Diese Aufgabe ist der dritte Teil unseres Website-Design- und -Entwicklungsprojekts, in dem Sie die Website verbessern, um (a) besser zugänglich, (b) besser durchsuchbar und (c) interaktiver / anpassungsfähiger.
A. Machen Sie Ihre Website zugänglich

Implementieren Sie die in der Vorlesung erläuterten Anforderungen an die Barrierefreiheit, d.

    Keine Frames und keine Tabellenlayouts.
    Seiten müssen auch ohne CSS lesbar sein.
    Bieten Sie eine Navigationspfadnavigation.
    Die Schriftgröße muss skalierbar sein.
    Verwenden Sie zum Hervorheben von Elementen nicht nur Farbe
    Die Vordergrund- und Hintergrundfarben müssen ausreichend kontrastiert sein (und dürfen nicht Rot mit Grün oder Blau mit Grün kombinieren).
    Verwenden Sie keine weiße Schriftfarbe mit dunkler Hintergrundfarbe.
    Stellen Sie ein einfarbiges alternatives Stylesheet bereit.
    Stellen Sie Textalternativen für nicht-textlichen Inhalt bereit.
    Definieren Sie Zugriffstasten für wichtige Navigationsoptionen (mithilfe des Attributs accesskey).
    Zählen Sie alle Navigationsoptionen mit dem Attribut tabindex auf, um sie mit der Tabulatortaste auswählen zu können.

Validieren Sie Ihre Website mit dem folgenden Validator für Barrierefreiheit:

    Cynthia: [http://www.cynthiasays.com/]

## B. Fügen Sie semantische Anmerkungen hinzu

... mit RDFa Lite mit den Vokabeln von schema.org, Dublin Core und Creative Commons. Das bedeutet, dass Sie Anmerkungen hinzufügen müssen

    Inhalte über von schema.org unterstützte Entitäten wie Personen, Ereignisse, Musik, Video usw. mit Hilfe der entsprechenden Entitätstypen von schema.org;
    die Metadaten Ihrer Webseiten (Autor, Erstellungsdatum usw.) mit Hilfe der entsprechenden Dublin Core-Eigenschaften; und
    Creative Commons-Lizenzinformationen mit Hilfe der entsprechenden Creative Commons-Klassen und -Eigenschaften.

Testen Sie Ihre Anmerkungen mit dem Testwerkzeug für strukturierte Daten von Google.
## C. Verbessern Sie Ihre Site mit JavaScript

Wählen Sie eines der folgenden Projekte:

    Implementieren Sie ein adaptives Hauptnavigationsmenü, z. B. basierend auf der in diesem Artikel beschriebenen Technik, oder noch besser basierend auf der Priorisierung von Menüelementen, wie in Priority + Navigation Pattern beschrieben und in PriorityNavigation.js implementiert.
    Fügen Sie einer (oder mehreren) Ihrer Webseiten eine zusammengesetzte Animation hinzu. Verwenden Sie die Webanimations-API.

VERBESSERUNGEN [Keine Punkte verloren]
- Der <title> -Inhalt im <head> -Element ist in mehreren HTML-Dateien falsch

- In den Elementen sind zu viele Klassen definiert, die nicht in der CSS-Datei definiert sind, und sie könnten aus den HTML-Elementen entfernt werden.

- Unnötige Verwendung von
  "<? xml version =" 1.0 "coding =" UTF-8 "?>
  <! DOCTYPE html
          PUBLIC "- // W3C // DTD XHTML 1.0 Transitional // DE"
          "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> "
am Anfang aller HTML-Dateien.

- HTML und CSS sind nicht gut eingerückt, was das Lesen und Erkennen möglicher Fehler erschwert

- Wird von Großbuchstaben wie TABLE, TH oder TR verwendet. Obwohl der Code funktioniert, wird empfohlen, alle Elementnamen von Fall zu Kleinbuchstaben zu homogenisieren.

- Konsolidieren Sie "html" -Einträge in der Datei "Testgrid.css"


- Used of uppercase element names like TABLE, TH or TR. Although the code works, it is advised to homogenize all element names case to lowercase.

- Consolidate "html" entries in the Testgrid.css file



* No frames and no table layouts.
* Pages must also be readable without CSS.
* Provide a breadcrumb navigation.
* The font size must be scalable.
* For emphasizing elements, do not only use color
* The foreground and background colors must contrast sufficiently with each other (and must not combine red with green or blue with green).
* Don't use white font color with a dark background color.
* Provide a monochromatic alternate stylesheet.
* Provide textual alternatives for non-textual content.
* Define access keys for important navigation options (using the accesskey attribute).
* Enumerate all navigation options with the tabindex attribute to allow selecting them with the tab key.
Validate your website with the following accessibility validator:

# `Cynthia:[http://www.cynthiasays.com/]`

