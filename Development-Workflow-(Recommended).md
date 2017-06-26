### A Guide On How To Start Development

**Recommended Software Tools**
* **Text Editor**: 
   * [Sublime Text](https://www.sublimetext.com/3)
   * [Atom](https://atom.io/)
   * Any Other Text Editor like (Vim or Emacs)
* **[XAMPP](https://www.apachefriends.org/index.html)** or **[MAMP](https://www.mamp.info/en/)** : For local development
* **FTP Client**: 
   * [WinSCP](https://winscp.net/eng/download.php)
   * [CyberDuck](https://cyberduck.io/?l=en)
* **SSH Client**: 
   * For Windows: 
     * [MobaXterm](http://mobaxterm.mobatek.net/download-home-edition.html)
     * [Putty](http://www.putty.org/)
     * [Bash on Windows 10](https://msdn.microsoft.com/en-us/commandline/wsl/about)
   * For Unix-Based OS: SSH is builtin the Terminal
* **Git**: 
   * Windows: 
      * [Git Bash](https://git-scm.com/downloads) 
      * [GitHub Desktop App](https://desktop.github.com/) (Easier) 
   * MacOS:  
      * (Recommended) Install git using [HomeBrew](http://brew.sh/) with `brew install git` 
      * Use [GitHub Desktop App](https://desktop.github.com/).
      * Download [Git](https://git-scm.com/downloads)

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


**Send Changes to Holonet (Updating Tool with Fixes/Features)**
 * Open a FTP Client
   * Alternatively you can SSH into Holonet and SCP the files over the server
 * Connect to hololnet.sdsc.edu with your login information
 * Navigate to /var/www/sdnap and upload the files that have been updated 
 * **Note:** You may need to delete the existing files first on the server before you can upload the updated files