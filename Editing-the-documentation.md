Before editing or making any changes, you will first need to create a new branch in which to do your work.
# Creating a new branch

1. Choose a descriptive branch name. It should be lowercase and hyphen-separated, such as `fuzzy-rules`. Also, it shouldn't start with `hotfix` or `release`. 
3. Create the branch from develop:   
`git checkout develop`   
`git checkout -b your-branch-name`

Creating a new branch is like doing a 'Save As' — the content from the `develop` branch is copied over into the new one.

# Writing in reStructuredText
This repository contains the source files of Oppia's documentation written in reStructuredText (reST) markup language. These files are parsed with the Sphinx documentation builder to build the HTML documentation on the hosting website.

reStructuredText is an easy-to-read plain text markup syntax. This [document](https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html) provides an exhaustive list of the different markup specifications for this language. 

For a more condensed explanation that focuses on the main formatting requirements you would need for Oppia's documentation, you can [watch this video](https://youtu.be/DSIuLnoKLd8?t=75) or read about the [main markup specifications](https://techwritingmatters.com/documenting-with-sphinx-tutorial-part-3-writing#Writing_with_reStructuredText), such as how to make something bold, add bullet points etc. See how things are done in the existing pages and adapt them to your needs.

## Editing existing pages
To edit an existing page, locate its .rst source file and open it in your favourite text editor. Make the changes required and save the file.

## Adding new pages
To add a new page, create a .rst file with a descriptive name in the section you want to add a file to, e.g. `docs/contributor/translate`.  
One option to add a new file in the command line is by using `vim`. For example, if you want to add a new file named 'translate' inside the contributor folder:  
1. Navigate to that folder in the command line: `cd docs/contributor`
2. Type `vim translate.rst`  
3. This opens up the new file in the command line. Press **i** to enter editing mode and make changes.
4. To save and quit the file, first press **Esc** to exit editing mode. Type `:wq` and press Enter. This brings you back to the command line, and your new file is created and saved with your content.  

You're not done yet! The new file must be added to the toctree (table of contents) in the `index.rst` file in order for Sphinx to recognize it. Using the above example, in the index file, find the toctree section and add the _translate_ file to the list in a new line under the **Contributors** toctree. Use a relative path and no extension so the entry looks like this: `contributor/translate`

## Adding images
1. Add the image to the images folder in the repository.
2. In the .rst file, go to where you want the image inserted and type  
`.. figure:: /images/imagename.png`  
   
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;`Image caption`  

* If you didn't have an image caption, replace the _figure_ directive above with _image_.
* The caption should be aligned directly below the 'f' in figure (3 spaces from the margin) and there should be a blank line above the caption.