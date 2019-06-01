Purpose
This is a learning project, and has no real utility on its own.  

Learning Objectives:
- Complete a relatively simple Python project from scratch.
- Practice the project setup, including Github integration with Pycharm.
- Practice performing and using input in the form of an API call.
- Practice handling the data in JSON format and restructuring it in a more useful form.
- Practice performing output in various forms, including a .csv file initially, and later possibly populating a sqlite database or displaying using a matplotlib graphical representation.

Work process - Use a Kanban Board to plan and execute work. Either on whiteboard, trello, or github.

Who: Me	What: Design Descript below	By When: Midnight 30 June 2019

The API Information and Key:
- Your API key is b169533341072045445577086b3041fd
- Within the next couple of hours, it will be activated and ready to use
- You can later create more API keys on your account page
- Please, always use your API key in each API call

Endpoint:
- Please, use the endpoint api.openweathermap.org for your API calls
- Example of API call:
api.openweathermap.org/data/2.5/weather?q=London,uk&APPID=b169533341072045445577086b3041fd

Useful links:
- API documentation https://openweathermap.org/apiall:

Basic Program Flow:
Start: Make API call every n minutes (n=10)
Transform Data in the JSON data to usable fields, then write it to a CSV file.
At command line, Print a status line, for example, Program has been running for x minutes, API calls processed.  Get user input to quit.
On quit command, save and close the CSV file.

