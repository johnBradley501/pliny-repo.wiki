# What is _Pliny_?

It should first be stated that in spite of who the author is, Pliny is not another TACT-like text analysis tool, or a digital resource like the _Peoples of Medieval Scotland_ – examples of two digital humanities projects in which the author of Pliny contributed in the other “side” of his digital humanities professional life.

Instead, the _Pliny_ project has been an undertaking to see how digital technology might be able to affect various aspects of traditional humanities scholarship: primarily notetaking and the subsequent use of notes in the work of scholarly interpretation.  As a significant part of this project a piece of software was created also called _Pliny_.

The software tool _Pliny_ was designed to provide an expression, a practical embodiment, of how this scholarship could be supported.  As such, it was aimed to support the widespread established (and traditionally non-digital) scholarly research practice. It focused on the scholarly acts of: 
* reading and reacting to that reading, 
* developing an interpretation which arises from that reading, and (most recently)
* expressing this interpretation in the writing of an article.

Ideally, then, the _Pliny_ project and the software it produced aimed to explore how digital approaches could be useful to existing scholarly practice rather than requiring the user to adopt new strategies to benefit. In this it was influenced by the thinking of Douglas Engelbart, who was the first to recognise (in the 1960s) that the computer could act as a tool to augment existing human knowledge-gathering and organising processes, and thereby perhaps transform them. It also was influenced by Vannevar Bush’s imaginary machine, the _Memex_, which also aimed at supporting individual research centred on the reading of primary and secondary sources: “[a] device in which an individual stores all his books, records, and communications, and which is mechanized so that it may be consulted with exceeding speed and flexibility." (from "As We May Think", _Atlantic Monthly_ 1945). This particular quote suggests a “digital archive” perspective on the digital support of scholarship.  Like the Memex, however (and in spite of this quote from Bush’s article), _Pliny_ was interested in digitally supporting what a use could do with materials in her/his repository.

## How is Pliny different from other Humanities Computing tools?
Most Humanities Computing (HC) tool development has focused on one of two uses for the computer: (i) resource preparation (XML, TEI and associated tools, multi-media preparation, web publishing, highly structured data representation and presentation, etc) and (ii) computer supported text analysis, including (these days) the big data and AI-oriented strategies.

_Pliny_ was not a tool to assist in either of these worthy tasks. Instead, it was conceived of as thought-piece for a tool that would support the individual, _personal_, aspects of traditional scholarship, and it aimed to support several important aspects of established individual scholarly practice which are not supported by mainstream HC tools. Thus, even though the site you are viewing now about _Pliny_ exists, _Pliny_ was never going to be a digital resource like a web site. Instead, its principal expression is through software that was an application that ran on a personal workstation because it supported the personal rather than the public/publishing side of scholarship. Because it supports personal research, _Pliny_ was constructed as an application that ran on its user’s personal computer. Since it itself was not a website, it could manage both materials from or not from the web -- ranging from on-line journals to digital image archives, and even non-digital materials such as books or journal articles, as well as web resources.

In this its connection with the Internet and WWW is perhaps interesting. Although Pliny was not a project of the web view of scholarship, it does have connections with the web to the extent that the web is nowadays a major resource upon which scholars draw in their personal research. To this end, then, it can help one manage information one wished personally to record about websites. One does not use Pliny _through_ a web browser like you might to work with an online scholarly resource such as an online digital edition, instead, one can use an online resource and incorporate your own observations _about_ it into Pliny. Indeed, an extended web browser is one of the components of the _Pliny_ system. Finally, recording notes in Pliny about a page on a website does not require that that website "supports" Pliny. For this reason, pretty well any website can be incorporated into a _Pliny_ user’s personal research collection.  All the information one gave to _Pliny_, including thoughts about a page found on the web, would be stored on the user’s own computer as entirely personal materials, rather than on a remote machine.

## The Three Phases of Traditional Research

The intent in Pliny was to support the three phases of traditional scholarly research:

1. First, the reading of a great range of source materials, and the addition of annotations or the creation of notes to record the reader’s initial reactions to what s/he has read. Early publications from the project focused on this: [Bradley 2006](https://doi.org/10.17613/s9va-bv48), [Bradley 2008](https://journals.tdl.org/jodi/index.php/jodi/article/view/209) and [Bradley 2008a](https://doi.org/10.1093/llc/fqn021).
1. Then, organising notes to find relationships between them. The organising principles for the notes emerge from intensive and extending thinking about the materials and the scholar’s reaction to them, and often involve both naming of a concept, and relating it to other concepts. How could the computer help here? Pliny provided a meta-structure that allowed its user to develop and express their own structure of concepts and relationships between them. See a description of this, from the point of view of the Semantic Web, in …..
1. In the end, pretty well all humanities researchers make the result of this work public in the form of a book or an article. For most of the life of the project Pliny did not give much to help with this. Recently, an experimental component has been created that explores how such a tool could be built that would be helpful in the process of transforming an organised connection of notes and thoughts stored in Pliny into the text of an article. See a brief introduction to this below, and some early thoughts on the issue at [Bradley 2009](https://doi.org/10.17613/4q71-2t42).
1. By storing notes and concepts digitally, Pliny provides for the potential to publish these digitally in some structured format. Early on a component was introduced into  Pliny that provided for the export of materials into a Topic Map format. More recently there has been thinking about how Pliny’s structures might map into RDF as well.  See [Bradley and Pasin 2013](https://doi.org/10.17613/fnn1-nn61) and [Bradley and Pasin 2017](http://www.digitalhumanities.org/dhq/vol/11/1/000279/000279.html).
1. Finally, although Pliny started out assuming that the principal kind of material that a user would be working with was narrative text (primary sources, articles and book in print, digital versions of articles and books), it became evident that the kind of interaction a researcher might have with non-traditional resources that have emerged from the digital humanities might also benefit from having mechanisms that could connect a user’s use of them into the Pliny framework. See [Bradley and Hill 2011](https://doi.org/10.17613/4ys8-c618) and [Bradley 2012](http://www.digitalhumanities.org/dhq/vol/6/2/000121/000121.html), and implications for modularity of digital tools at [Bradley 2007](https://doi.org/10.17613/d7ha-r051) and [Bradlay 2011](https://doi.org/10.17613/8ynv-wt02).

You can see these three phases represented pictorially here:

![Three phase of scholarship figure](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig01.gif)

## _Pliny_ and Phase 1: Reading and Annotation 
_Pliny_ provided personal annotation mechanisms that are able to be attached in a standoff fashion to established public and private digital resources: web sites, images, text (most richly as PDF). It could also be used to record notes that arose from the reading of non-digital (print) material. Furthermore _Pliny_ could be extended to support annotation of other digital media not currently supported such as TEI/XML or digital video or audio -- indeed, _Pliny_ was coded in such a way to facilitate this kind of extension as much as possible. See some discussion about the significance of this in [Bradley 2007](https://hcommons.org/deposits/item/hc:44049/).

Pliny was deliberatively created in such as way so that it would not be tied to the facilities of any particular web site or digital resource. Users can annotate broadly across any number of digital resources containing materials of the kind mentioned above, and in this way begin the process of knitting together a broad range of seemingly disparate digital and non digital objects into a single personal connection. Furthermore, because of its base within Eclipse, Pliny’s annotation mechanisms could be integrated into other independently developed tools also running under the Eclipse platform. Indeed, the Pliny project explored how this would work by adding Pliny annotation support to resources as varied as Google Maps, WordHoard, and WikiData.

Out of the box, the range of resource types Pliny supported are shown here: 

![What Pliny supports out of the box](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig02.gif)

### Examples of Pliny Annotation

Here are two examples of annotation within Pliny:

* In this first example two notes have been attached to a page from the Old Bailey website. Any time you revisit the same web page the same notes will appear, and you can change or add to them any time you like.

![Old Bailey Website in Pliny](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig03.png)

* Here is an example of some annotations added to a page in a PDF document. Similar facilities are available to add annotations to images. 

![Annotating a PDF document](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig04.png)


### Exploring Pliny with other data types

We’ve seen the conventional data forms that Pliny supported out of the box.  However, as part of the project we explored how other kinds of data could be incorporated into Pliny, and thought a little about what significance including them might have.  To this end we developed prototype annotation tools for Google Maps, for Version 1 of the Victoria and Albert Museum’s [VAM Collections data format](https://developers.vam.ac.uk/guide/v2/welcome.html), for Northwestern University’s WordHoard application, and for RDF data from sites like WikiData – plus several others. See [Bradley 2008b](https://hcommons.org/deposits/item/hc:44199/), [Bradley 2021](http://www.digitalhumanities.org/dhq/vol/6/2/000121/000121.html) and [Bradley and Pasin 2017](http://www.digitalhumanities.org/dhq/vol/11/1/000279/000279.html) for more information.

Here is one screenshot of the Pliny/Wordhoard integration:

![Pliny and Wordhoard integration](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig07.png)

.. and a view of the prototype RDF display that shows RDF data from DBPedia represented graphically, with integrated Pliny notes.

![Pliny annotating RDF](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig08.png)

## _Pliny_ and Phase 2: Developing an Interpretation

_Pliny_ went beyond supporting annotation of a range of resources. It also helped its user develop an organisational structure for his/her notes that facilitates their interpretation. A _Pliny_ user could organise his/her note collections using several different paradigms in combination: (i) 2D surface, (ii) Hierarchical (nesting), (iii) Linking and Reference and (iv) Classification. You can see these techniques working in the following screenshot of a _Pliny_ object that a user might create:

![Developing an Interpretation in Pliny](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig05.png)

A use of 2D space for layout and the availability of nesting of materials (for grouping together) supports a kind of visualisation of the materials to enhance the user's ability to see and develop categories and their associations.

The relationship between notes and the concepts they represent was not necessarily hierarchical. Here, _Pliny_’s containment view shows us that the note “uses of space for study” appears in two containing notes – “Pliny: What’s it for?” and “Strategies for managing notes”. Similarly, “Cartesian sense of space” appears in two containers:


![Pliny's containment view](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig06.gif)

## _Pliny_ and Phase 3: Publication
Some work has been done to explore how _Pliny_ could usefully support the publication phase of research: how could such a system help a user take a collection of notes and materials that represent an interpretation of ideas that arise from materials that one has read (as described above) and turn this into materials suitable for publication? There are two aspects to this:

* First, Pliny data can be used to represent a structural map of concepts and references to sources. This could be presented in a formal manner as a Topic Map or a set of RDF. From early on in the project, the _Pliny_ programme contained a prototype exporter that could write Pliny materials out into a Topic Map. This ended up being only partially completed work. More recently, the project developers also explored how Pliny data could be exported as RDF ([Bradley and Pasin 2017](http://www.digitalhumanities.org/dhq/vol/11/1/000279/000279.html)).

* Second, Pliny data could be used to support the development of an argument that would be presented though an article or a book. To what extent could argument development (for traditional article writing) be supported by _Pliny_? This certainly seemed to be a more complex task than the task of mapping this material into Topic Maps or RDF. This is in part because the argument becomes something that is organised in a temporal sense: ideas must be presented in the right order, and a user who is writing an article, while taking ideas from his/her Pliny materials while working to find the right order for them may also find that material like connecting text needs to be incorporated so that the argument flows properly.  For example, perhaps an argument will work best when the ideas it contains need to be revisited several times in the course of the article, each time in a more detailed manner.

To this end, recently a preliminary tool to support this second, more traditional, act of publication has been developed to allow this transformation from graphical space to temporally organised text to be explored. It is tentatively called the Organiser, and here it is in operation:

![The "Organiser" in Pliny](https://github.com/johnBradley501/pliny-repo/blob/master/figures/fig09.png)

Considerably more could be said about the _Organiser_, but in the screenshot of it in action one can see sees the article text while it is being created on the left.  Article text is divided into blocks in the organiser, and the current block structure is shown on the right.  A block can be taken from Pliny reference spaces like the one shown in the middle by dragging it from there to a location in the text area.  Blocks can be re-organised and their text rewritten, and they can retain their link to the object in the reference space from which they originated.  At any point the article text can be exported to Microsoft Word format.
