# Creating a Member Page

### Log in to GitHub
To create a member page, you will first need an [account](https://github.com/). <br>
Then, request access to the website.
Please email [Caleb Fung](mailto:caleb.fung@utdallas.edu) know what you GitHub user name is and he will add you as a collaborator.

### Access to Git
You can either [install](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) Git on your machine, or download the GitHub desktop [application](https://desktop.github.com/).

### Creating a branch
Either [download](https://github.com/anrlutdallas/anrlutdallas.github.io/archive/master.zip) the .zip file or use command line to clone (copy) the repository onto your local machine. <br>
Create a new branch with the desktop application.
Alternatively you can use command line with the commands `git branch <your branch name>` and `git checkout <your branch name>`.

### Creating a new member page
Under `project root/people/` create a .html file. <br>
For example if your name is Temoc, your page would be `temoc.html`. Refer to Ashkan's [page](https://github.com/anrlutdallas/anrlutdallas.github.io/blob/master/people/ashkan.html) as an example. <br>
After you have updated your page, go to `project root/team.html` and add your picture to the corresponding location in the file.

### Updating changes
When you are ready to submit your changes, run these commands to push to your branch: <br>
`git add *` <br>
`git commit -m 'add <name>\'s page'` <br>
`git push -u origin <your branch name>` <br>
Now, push to the master branch: <br>
`git checkout master` <br>
`git pull origin master` <br>
`git merge <your branch name>` <br>
`git push origin master` <br>
Refresh and you should see your changes. <br>

### Contact
If you have any questions, feel free to contact [Caleb Fung](mailto:caleb.fung@utdallas.edu) know what you GitHub user name is and he will add you as a collaborator.