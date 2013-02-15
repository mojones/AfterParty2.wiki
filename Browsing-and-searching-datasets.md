Note: afterParty is under active development, so the current version may differ slightly from screenshots.

# Studies, species and assemblies

The highest level of organization for afterParty websites is the **study**. Most afterParty instances (e.g. the public-facing instance at afterparty.bio.ed.ac.uk) hold multiple studies. A study represents a collection of related transcriptomes, often from a number of related species. Each study contains one or more **compound samples**. A compound sample is often (but not necessarily) a species. Each species can have one or more assemblies. Here's a screenshot of the study page for a typical transcriptome derived from an RNA-seq experiment. This study has only a single species. 

![an example study](http://i.imgur.com/Go94Q4t.png)

Clicking on the species name takes us to the page for that species:

##The species page

![an example species](http://i.imgur.com/HzyXm6j.png)

Several of the elements on this page are re-used throughout afterParty, so we will examine them in order from top to bottom.

####Breadcrumbs bar

Most pages in afterParty have a bar like this at the top, which you can use to navigate around a dataset. Links go to pages higher up in the hierarchy.

![breadcrumbs](http://i.imgur.com/enEfTzJ.png)

####Action buttons for a set of contigs.

A row of buttons which allow you to carry out different actions on the set of contigs belonging to this species. 

![action buttons](http://i.imgur.com/wT6irHC.png)

Clicking "View contig set" will take you to a page showing details of all contigs for this species (more on these pages later). Clicking "Search contigs" will bring up a search form which allows you to search the contig annotations for a search term.

![search form](http://i.imgur.com/I8pYjWm.png)

Enter your query in the box and press the "search" button. You can use boolean operators like & and |. You can also control the number of results returned - asking for more results usually takes a little bit longer. 

Clicking "BLAST contigs" will bring up a form that allows you to paste in a sequence and carry out a BLAST search against the contigs for this species. 

![blast form](http://i.imgur.com/QKrSxLZ.png)

Clicking "Download contigs" will download all the contigs for this species in FASTA format. 

####Sample list
A list of all the samples for this species - none in the case of this particular dataset.

##Assembly list
A list of the assemblies for this species. This one has just a single assembly. Clicking on the assembly name will take you to the assembly page.

![assembly list](http://i.imgur.com/3NDHvil.png)

####Contig table
An interactive table showing a list of contigs - in this case, all the contigs belonging to this species. Contig tables appear on many of the pages in afterParty and they all behave the same way. 

![contig table](http://i.imgur.com/mxmUomD.png)

The columns are fairly self-explanatory: contig name, length, mean quality and coverage (where available - this particular dataset doesn't have quality / coverage data so these fields all read 1) and GC content. The Annotation column contains a number of lines, each of which shows the highest-scoring annotation description of a particular type (BLAST, PFam, TIGRFam and Gene3D) along with the Evalue. Clicking on a contig name takes you to the contig detail page where you can see all annotations. You can use the pagination buttons on the bottom to page through the list of contigs and the column headers to sort (be patient!). You can type in the search box to quickly filter contigs be annotation (but if you want to carry out a more thorough search, use the search form as described above).

##The assembly page

If we click on the name of the assembly in the assembly list, we'll end up on the assembly page, which looks very similar to the species page:

![assembly page](http://i.imgur.com/LBMW1IP.png)

There's a small table of summary statistics in the top right, but other than that it has more-or-less the same elements. Notice that there's one more layer in the breadcrumb bar. The action buttons and the contig table refer to all contigs in this assembly, but they behave exactly the same as on the species page. 

##The Contig Set page

This is the page that lets you view one or more contig sets in detail. A contig set is just a collection of contigs within a study, so there are lots of ways to end up on one of these pages. We've already seen that there are per-species and per-assembly contig sets; but you can also create a contig set from the results of an annotation search (more on that below) or a BLAST search.

The top of the contig set page has the familiar elements: a row of action buttons and a table of contigs.

![contig set page](http://i.imgur.com/fKMnrZN.png)

The bottom of the contig set page has an interactive chart showing different metrics. This bit of the page can take a long time to load, as it's transferring a lot of data. When the page first loads, it's set to show a histogram of contig length:

![length chart](http://i.imgur.com/UspFKZM.png)

If you hover over a point on the chart, you'll see a popup with the exact values. There are various things we can do with the chart. Use the "Y-axis scale" button to switch from a linear to log scale:

![length chart](http://i.imgur.com/rw04o8J.png)

Or use the "Frequency scaling" button to switch the Y-axis from absolute number of contigs to number per thousand contigs:

![length chart](http://i.imgur.com/O8G845M.png)

Use the "x-axis displays" button to view histograms of a different metric e.g. GC content:

![length chart](http://i.imgur.com/Yp8xaVR.png)

