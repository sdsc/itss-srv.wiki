### A Guide On How To Start Development

**Recommended Software Tools**
* **Text Editor**: 
   * [Sublime Text](https://www.sublimetext.com/3)
   * [Atom](https://atom.io/)
   * Any Other Text Editor like (Vim or Emacs)
* **[XAMPP](https://www.apachefriends.org/index.html)** : For local development
* **FTP Client**: 
   * [WinSCP](https://winscp.net/eng/download.php)
   * [CyberDuck](https://cyberduck.io/?l=en)
* **SSH Client**: 
   * For Windows: 
     * [MobaXterm](http://mobaxterm.mobatek.net/download-home-edition.html)
     * [Putty](http://www.putty.org/)
   * For Unix-Based OS: SSH is builtin the Terminal
* **Git**: 
   * Windows: 
      * [Git Bash](https://git-scm.com/downloads) 
      * [GitHub Desktop App](https://desktop.github.com/) (Easier) 
   * MacOS:  
      * (Recommended) Install git using [HomeBrew](http://brew.sh/) with `brew install git` 
      * Use [GitHub Desktop App](https://desktop.github.com/).
      * Download [Git](https://git-scm.com/downloads)
   * Linux: Install git using "sudo apt-get install git"

**Cloning Repo**
* **Using GitHub Desktop (Easiest)**
  * Open application, enter login information 
  * Click on the plus icon and select clone
  * Then select itss-srv, and click "clone itss-srv"
  * Finally, choose directory to clone repo. 
* **Using Command-Line Git (SSH)**
  * Create and Add SSH Keys to your GitHub Account
  * See [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) for Creating keys
  * See [here]( https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) for adding keys to GitHub account
  * Once the ssh-keys are setup
    * Windows: Open Git Bash, and enter `git clone git@github.com:sdsc/itss-srv.git`
    * Mac/Linux: Open terminal, and enter `git clone git@github.com:sdsc/itss-srv.git` 

**Setting Up and Using XAMMP**
 * Open XAMMP Control Panel
 * Start XAMMP by clicking `Start` button
   * **NOTE** If you have Skype installed, you need to disable the use of Port 80 and 443 in the Skype settings
 * Change the Document Root to the GitHub Repo
   * Click on Config and select httpd.conf
   * Find and Replace
     * Windows: `C:/Users/<user>/Documents/htdocs` to `C:/Users/<user>/<location of repo>`, you should have to do this twice
     * Mac/Linux: Placeholder
 * To use XAMMP, on the control panel click on start
   * Then click on admin, after the Apache server has started, should take you the homepage of the Service Tool
   * Alternatively, visiting `localhost` on a web browser will do the same as the admin button 

**Using Git (If you know how feel free to skip this part)**
 * Using Command Line Git or Git Bash
   * Open a terminal or Git Bash, navigate to repo
   * Create a development branch if it does not exist otherwise use existing development branch
     * Create a new branch, `git checkout -b <branch name>`
     * Switch to existing branch `git checkout <branch name>`
     * Creating multiple dev branches is useful when working with multiple people, each feature or fix can get a branch
   * Use the development branch to work changes for the tool.
     * Commit changes (i.e save changes), add modified files using `git add <files>` then `git commit -m <message>`
   * When done working on changes (Fixed bugs or new features), push files
     * Push changes using, use `git push -u origin <branch>`
   * Merge branch into Master
     * Add the changes to the Master Branch
     * If not currently on Master, checkout master.
     * Make your Maser branch is up to date, by doing `git pull`
     * Merge changes, do `git merge <branch> `
       * You may get merge conflicts when doing this
         * To Fix, open the conflicted files, find the merge conflicts.
         * Edit the file so that it has the changes you want.

**Send Changes to Holonet (Updating Tool with Fixes/Features)**
 * Open a FTP Client
   * Alternatively you can SSH into Holonet and SCP the files over the server
 * Connect to hololnet.sdsc.edu with your login information
 * Navigate to /var/www/Services and upload the files that have been updated 
 * **Note:** You may need to delete the existing files first on the server before you can upload the updated files