This tutorial will take you through the steps required to create a transcriptome resource using AfterParty, starting with an existing assembly (i.e. you have already assembled your raw reads into contigs which you will upload and annotate using AfterParty). This tutorial has an accompanying screencast which we strongly recommend you watch:

http://www.youtube.com/watch?v=CkXL8ElpX4I

##Assumptions
We will assume that you have already generated a set of assembled transcripts (hereafter, **contigs**) in either .ace or .fasta format. If you are creating a dataset for the first time we strongly recommend that you go through the process first using a test dataset in .ace format which you can download [here](https://raw.github.com/mojones/AfterParty2/master/sample_data/smallAssembly_out.ace).

**Warning: if your operating system has a compression utility installed then it may try to use it to open .ace files. This is because the ace assembly format shares the .ace file extension with an obscure compression format. There is no need to actually open the .ace file for the purpose of this tutorial, but if you do want to view it, the best way is to open it manually in a text editor.**

If you have a FASTA file of contigs, then the steps required will be exactly the same, but your contigs will not have quality/coverage estimates or read mapping data.

We will also assume that you have a username/password for a running AfterParty instance. If you would like to try AfterParty but don't yet have an account, drop us an email to **martin.jones@ed.ac.uk** and we will create one for you on the public AfterParty server at `afterparty.bio.ed.ac.uk`

##Instructions

###Create a study

Point your browser to the AfterParty instance you are using (e.g. `afterparty.bio.ed.ac.uk`) and click **login**. Enter your username and password on the login page and click the login button.

![login form](http://i.imgur.com/FWmp9yf.png)

Click **my studies** on the navigation bar at the top of the page and select **add new**. 

![create a study](http://i.imgur.com/akQA2aO.png)


AfterParty will create a new study and display a green message at the top of the screen informing you of this fact. To dismiss the message, click the **x** at the right. When you are logged in, and looking at one of your own studies, you can edit the names and descriptions of most things. You will see a pencil icon next to things that you can edit. To edit the study name, just click on it and you'll get a text entry box. Type the new name (e.g. "my first study") and hit the **save** button. 

![editing a study name](http://i.imgur.com/j2jUvgU.png)

###Create a compound sample and an assembly

In AfterParty, all assemblies (and by extension, contigs) belong to a compound sample. This usually represents a species. To create a new compound sample, click the **add new compound sample" button. 

![create a compound sample](http://i.imgur.com/I7ZlF6K.png)


You'll be taken to the compound sample page and get a green message as before. Just like with the study you created, you can edit the name of the compound sample by clicking on it. Change the name to "L. sigmodontis" (assuming you're using the sample dataset).

![rename compound sample](http://i.imgur.com/goAXVKE.png)

At this point, if you were adding raw sequence data you would need to create the rest of the metadata - **samples**, **experiments**, **runs**, etc. For this tutorial, however, we are not dealing with raw reads so we don't have to do that. Instead we want to create a new assembly. Click the **add new assembly** button

![add new assembly](http://i.imgur.com/tFlckZO.png)

and when you get to the page for the new assembly, edit the name to something meaningful. 

![edit assembly name](http://i.imgur.com/JyvSu8b.png)


###Upload contigs

The assembly page has a number of tabs for carrying out various actions. We want to upload some contigs, so click the **upload contigs** tab and from the dropdown menu select **ACE**. 

![uploading contigs](http://i.imgur.com/RBD9VgZ.png)

You'll see a very simple file upload form with a **choose file** button. Click this button and select the .ace file that you downloaded earlier, then click the **upload and create contigs** button. 

![pick an ACE file](http://i.imgur.com/PF8XFUp.png)

AfterParty will now start processing the file and adding the contigs from your assembly. While this is happening, AfterParty displays a list of jobs so you can monitor the progress (large assemblies take quite a long time to process). The test dataset is very small, so the job will probably be finished almost as soon as the page loads. To see the results of upload the contigs, you can either hit the "back" button in your browser and reload the assembly page, or click "go to result" in the right-hand column of the **completed jobs** table.

![background jobs](http://i.imgur.com/9OMElfN.png)

###Take a look at your assembly

Either way you will end up at the assembly page again, but this time it should look a bit more interesting (if you used the back button, you might have to hit refresh to see the changes). There's a small table of assembly stats on the right - if you're using the sample dataset you should have 17 contigs with a span of 13,641 bases. Below the assembly description is a row of buttons.

![top of assembly page](http://i.imgur.com/jHmJOMY.png)

 **view contig set** will take you to the contig set page for the assembly, and let you view the contigs on a chart (see other tutorials for more details on this page). **search contigs** won't work yet, because you have not added any annotation. **BLAST contigs** lets you paste in a sequence to be searched against your contigs, and **download contigs** will download them in FASTA format. 

At the bottom of the page is a table showing all the contigs in this assembly. 

![assembly contigs table](http://i.imgur.com/b33gMhy.png)

These contig tables are found on several different pages in AfterParty. You can click the column headers to sort by name, length, quality or coverage, ascending or descending. You can adjust the number of contigs shown at one time using the dropdown menu on the top left and page through the list of contigs using the links at the bottom right. You can type in the search box to filter the contigs, but this will not do much right now because there is no annotation yet. Speaking of which...

###Add BLAST annotation

To add BLAST annotation to your contigs, click the **generate BLAST annotation** button on the **Generate annotation** tab. 

![generating annotation](http://i.imgur.com/vyTnEa7.png)

You'll be taken to the list of running jobs again, but this time it will take quite a bit longer. The **progress** column tells you how many contigs have been BLASTed and how long you will have to wait. 

![blast progress](http://i.imgur.com/uI7vnEJ.png)

For the sample dataset, this should only be a few minutes, so wait until the job is finished, then go back to the assembly page. You will notice that the contig table looks a little bit more interesting. Some of the contigs (but not all!) have entries in the **annotation** column. 

![contigs with annotation](http://i.imgur.com/OCxM8V7.png)

If you click on the contig name in the first column (with the eye symbol) you will be taken to the overview page for that contig and see where the BLAST hits are. 

![single contig](http://i.imgur.com/jwc8AY2.png)

You can also type in the **search** box at the top right of the table to filter the contigs by annotation. Try typing "mitochondrial". 

![filtering annotations](http://i.imgur.com/6ipDk4u.png)


###Add interproscan annotation

To add InterProScan annotation to your contigs, just click the **generate InterProScan annotation** button. 

![interproscan annotation](http://i.imgur.com/v9AQUcS.png)

You'll probably have to wait a bit longer than you did for the BLASTs. Once the job is finished, go back and reload the assembly page. You'll see quite a lot more in the **annotation** column. 

![fully annotated contigs](http://i.imgur.com/i9sTiKk.png)

Congratulations, you are done! Now onto the fun stuff - [exploring a dataset](BrowsingAndSearchingDatasets).