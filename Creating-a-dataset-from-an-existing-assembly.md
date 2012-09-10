This tutorial will take you through the steps required to create a transcriptome resource using AfterParty, starting with an existing assembly (i.e. you have already assembled your raw reads into contigs which you will upload and annotate using AfterParty).

##Assumptions
We will assume that you have already generated a set of assembled transcripts (hereafter, **contigs**) in either .ace or .fasta format. If you are creating a dataset for the first time we strongly recommend that you go through the process first using a test dataset in .ace format which you can download [here](https://raw.github.com/mojones/AfterParty2/master/sample_data/smallAssembly_out.ace).

If you have a FASTA file of contigs, then the steps required will be exactly the same, but your contigs will not have quality/coverage estimates or read mapping data.

We will also assume that you have a username/password for a running AfterParty instance. If you would like to try AfterParty but don't yet have an account, drop us an email to **martin.jones@ed.ac.uk** and we will create one for you on the public AfterParty server at `afterparty.bio.ed.ac.uk`

##steps follow below

###create a study

Point your browser to the AfterParty instance you are using (e.g. `afterparty.bio.ed.ac.uk`) and click **login**. Enter your username and password on the login page and click the login button.

Click **my studies** on the navigation bar at the top of the page and select **add new**. AfterParty will create a new study and display a green message at the top of the screen informing you of this fact. To dismiss the message, click the **x** at the right. When you are logged in, and looking at one of your own studies, you can edit the names and descriptions of most things. You will see a pencil icon next to things that you can edit. To edit the study name, just click on it and you'll get a text entry box. Type the new name (e.g. "my first study") and hit the **save** button. 

###create a compound sample and an assembly

In AfterParty, all assemblies (and by extension, contigs) belong to a compound sample. This usually represents a species. To create a new compound sample, click the **add new compound sample" button. You'll be taken to the compound sample page and get a green message as before. Just like with the study you created, you can edit the name of the compound sample by clicking on it. Change the name to "L. sigmodontis" (assuming you're using the sample dataset).

At this point, if you were adding raw sequence data you would need to create the rest of the metadata - **samples**, **experiments**, **runs**, etc. For this tutorial, however, we are not dealing with raw reads so we don't have to do that. Instead we want to create a new assembly. Click the **add new assembly** button, and when you get to the page for the new assembly, edit the name to something meaningful. 

###upload contigs

The assembly page has a number of tabs for carrying out various actions. We want to upload some contigs, so click the **upload contigs** tab and from the dropdown menu select **ACE**. You'll see a very simple file upload form with a **choose file** button. Click this button and select the .ace file that you downloaded earlier, then click the **upload and create contigs** button. 

AfterParty will now start processing the file and adding the contigs from your assembly. While this is happening, AfterParty displays a list of jobs so you can monitor the progress (large assemblies take quite a long time to process). The test dataset is very small, so the job will probably be finished almost as soon as the page loads. To see the results of upload the contigs, you can either hit the "back" button in your browser and reload the assembly page, or click "go to result" in the right-hand column of the **completed jobs** table.


