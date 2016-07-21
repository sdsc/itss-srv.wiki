### A Guide On How To Start Development

**Recommended Software Tools**
* **Text Editor**: Sublime Text, Atom or anyone you like
* **XAMPP** : For local development
* **FTP Client**: WinSCP or CyberDuck, used for Uploadind Files to Holonet Server
* **SSH Client**: 
   * For Windows: MobaXterm or Putty
   * For Unix-Based OS: SSH is builtin the Terminal
* **Git**: 
   * Windows: Git Bash or GitHub Windows Desktop App. 
   * MacOS:  Install git using [HomeBrew](http://brew.sh/) with `brew install git` or use Github Desktop App.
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

**Setting Up XAMMP**
 * Open XAMMP Control Panel
 * Change the Document Root the the GitHub Repo
   * 