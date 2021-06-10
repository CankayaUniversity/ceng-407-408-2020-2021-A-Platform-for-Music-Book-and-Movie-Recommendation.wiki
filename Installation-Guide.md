## Prerequisites:
 -Install [IntelliJ Idea](https://www.jetbrains.com/idea/download/#section=windows), [PyCharm](https://www.jetbrains.com/pycharm/)

1)	Install the zip/tar.gz source from the link: 
https://github.com/CankayaUniversity/ceng-407-408-2020-2021-A-Platform-for-Music-Book-and-Movie-Recommendation/releases/tag/v1.1
2)	Extract the source code

 ## Recommender server installation guide
•	Install [Python 3.8+](https://www.python.org/downloads/)

•	Open the PyCharm coding environment

•	Open the “Recommender Server” folder in the PyCharm

•	File -> Settings -> Project: Recommender Server -> Python Interpreter: select 3.8

•	Add Configurations -> Add new run configuration -> select python, then select script path “Server.py” inside the “Recommender Server” folder -> apply -> ok

•	Select run or debug option

•	If you see the “Server started http://localhost:5000” message on the console, the recommender server has compiled and started running successfully.

## Frontend installation guide
•	Install [npm](https://nodejs.org/en/download/)

•	Open the IntelliJ coding environment

•	Open the “quirec-frontend” folder in the idea

•	Execute “npm install” command on the terminal inside the idea

•	After successful npm install, execute “npm run serve” command on the terminal inside the idea 

•	If you see the 

“ App running at:
  - Local:   http://localhost:8080/
  - Network: http://192.168.0.102:8080/”


messages on the console, the frontend has compiled and started running successfully.

## Backend installation guide
•	Open the IntelliJ coding environment

•	Open the “quirec” folder in the idea

•	Change the postgresql information according to you from “main -> resources -> application.properties”

•	Select run or debug option

•	If you see the “Started QuirecApplication” message on the console, the backend has compiled and started running successfully.
