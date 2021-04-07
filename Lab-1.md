# Prerequisites
- Download and install Python. It may be downloaded 
   * [with Anaconda distribution](https://docs.anaconda.com/anaconda/install/) which also includes [Conda](https://docs.conda.io/en/latest/) (recommended)  
   * [by a direct link](https://www.python.org/downloads/)  
_Pay attention you may have system Python installed. Make sure you know how to prevent conflicts or sort them out otherwise use Anaconda._
- Download and install pip. 
   * If you have Anaconda installed just run the following command from the command line:
```sh
~ conda install pip
```
*
   * Otherwise use [the official documentation](https://pip.pypa.io/en/stable/installing/)
- Download and install PyCharm Community IDE. It may be downloaded 
   * [via JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/) (recommended)  
   * [by a direct link](https://www.jetbrains.com/pycharm/download)  
_You may use any other IDE you prefer but PyCharm will be used as IDE in the description below._  
- [Download and install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)  
- [Download and install Postman](https://learning.postman.com/docs/getting-started/installation-and-updates/)
# Task description
1. [Create a GitHub account](https://github.com/join) (or [use an existing one](https://github.com/login))
2. Fork [basic-backend repository](https://github.com/kisliakovsky/basic-backend) ([instruction](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo))
3. Clone the forked repository to your local machine ([video instruction](https://youtu.be/aBVOAnygcZw))   
_The video instruction is for Intellij IDEA but can be applied to PyCharm as well_
4. Open the cloned repository in PyCharm Community IDE
   * Select Conda Python interpreter if you have Anaconda installed  
     ![](./python_interpreter.png)
5. Run the server ([instruction](https://github.com/kisliakovsky/basic-backend/blob/main/README.md#launch-from-the-command-line))
6. Try to send requests to the server using [its API description](https://github.com/kisliakovsky/basic-backend/blob/main/README.md#server-api)  
GET requests may be sent from the browser  
![](./browser_request.png)  
To send both GET and POST requests you may use Postman. Also you may import [the Postman collection for the server](https://github.com/kisliakovsky/basic-backend/blob/main/basic-backend.postman_collection.json).
7. Explore [the source code of the server app](https://github.com/kisliakovsky/basic-backend/tree/main/project) 
   - Find HTTP request handlers and SQL statements
   - Take a look at [the script](https://github.com/kisliakovsky/basic-backend/blob/main/script/db_init.py) to prepare [SQLite DB file](https://github.com/kisliakovsky/basic-backend/blob/main/db/main.db)
8. Add a user with **your name** and a random phone number to DB either [with HTTP request](https://github.com/kisliakovsky/basic-backend#create-a-user) or with SQL statement.
9. Commit and push changes ([instruction](https://www.jetbrains.com/help/pycharm/commit-and-push-changes.html))
10. Send a link to your forked repository to the group chat in Telegram

 