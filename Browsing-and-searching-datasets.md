Note: afterParty is under active development, so the current version may differ slightly from screenshots.

# Studies, species and assemblies

The highest level of organization for afterParty websites is the **study**. Most afterParty instances (e.g. the public-facing instance at afterparty.bio.ed.ac.uk) hold multiple studies. A study represents a collection of related transcriptomes, often from a number of related species. Each study contains one or more **compound samples**. A compound sample is often (but not necessarily) a species. Each species can have one or more assemblies. Here's a screenshot of the study page for a typical transcriptome derived from an RNA-seq experiment. This study has only a single species. 

![an example study](http://i.imgur.com/Go94Q4t.png)

Clicking on the species name takes us to the page for that species:

![an example species](http://i.imgur.com/HzyXm6j.png)

Several of the elements on this page are re-used throughout afterParty, so we will examine them in order from top to bottom.

##Breadcrumbs bar

Most pages in afterParty have a bar like this at the top, which you can use to navigate around a dataset. Links go to pages higher up in the hierarchy.

![breadcrumbs](http://i.imgur.com/enEfTzJ.png)

##Action buttons for a set of contigs.

A row of buttons which allow you to carry out different actions on the set of contigs belonging to this species. 

![action buttons](http://i.imgur.com/wT6irHC.png)

Clicking "View contig set" will take you to a page showing details of all contigs for this species (more on these pages later). Clicking "Search contigs" will bring up a search form which allows you to search the contig annotations for a search term.

![search form](http://i.imgur.com/I8pYjWm.png)

Enter your query in the box and press the "search" button. You can use boolean operators like & and |. You can also control the number of results returned - asking for more results usually takes a little bit longer. 

Clicking "BLAST contigs" will bring up a form that allows you to paste in a sequence and carry out a BLAST search against the contigs for this species. 

![blast form](http://i.imgur.com/QKrSxLZ.png)

Clicking "Download contigs" will download all the contigs for this species in FASTA format. 

##Sample list
A list of all the samples for this species - none in the case of this particular dataset.

##Assembly list
A list of the assemblies for this species. This one has just a single assembly. Clicking on the assembly name will take you to the assembly page.

![assembly list](http://i.imgur.com/3NDHvil.png)

##Contig table
An interactive table showing a list of contigs - in this case, all the contigs belonging to this species. Contig tables appear on many of the pages in afterParty and they all behave the same way. 

![contig table](http://i.imgur.com/mxmUomD.png)

The columns are fairly self-explanatory: contig name, length, mean quality and coverage (where available - this particular dataset doesn't have quality / coverage data so these fields all read 1) and GC content. The Annotation column contains a number of lines, each of which shows the highest-scoring annotation description of a particular type (BLAST, PFam, TIGRFam and Gene3D) along with the Evalue. Clicking on a contig name takes you to the contig detail page where you can see all annotations. You can use the pagination buttons on the bottom to page through the list of contigs and the column headers to sort (be patient!). You can type in the search box to quickly filter contigs be annotation (but if you want to carry out a more thorough search, use the search form as described above).