Get a list of Repositories in a Github account
Use one of the two programs in [Get-ListOfRepositories](https://github.com/OgJAkFy8/feathered-boa/tree/main/Get-ListOfRepositories) to return a list of public repositories in a user's Github account.  This is done by using a **request** call to the Github API. 

## Program versions 
There are two versions.  One that creates a file and another that adds it to the clipboard
1. clip-ListOfRepos.py - Returns the list based on the menu options to the clipboard, so it can be pasted.
1. get-ListofRepos.py  - Returns the list based on the variables modified in the module to a file.

## Usage of both Modules
 
### Get-ListofRepos
  - Open the file `get-ListofRepos.py` 
  - Modify the following variables:
    - outfilename - This is the initial filename that will be modified with the _username_ and _date/time_ stamp.
    - username - This can be done in the script and then comment out the _input_ line.
```Python
outfilename = 'RepositoryList.txt' 
# username = 'OgJAkFy8'  
username = input("Enter the github username: ")  
```
  - Run the program by pressing **F5** or **ALT+F** _Run_
`>>> Enter the github username: OgJAkFy8` 
  - The filename will be displayed in the console.

### Clip-ListofRepos
  - Open the file `get-ListofRepos.py` 
  - Modify the username variable:
username - This can be done in the script and then comment out the _input_ line.
```Python
# username = 'OgJAkFy8'  
username = input("Enter the github username: ")  
```

- Run the program by pressing **F5** or **ALT+F** _Run_ 
- Select the output format, based on the menu options.
  - 1: 'Markdown Name w/Link' -  _OUTPUT EXAMPLE:_ `[amazing](https://github.com/OgJAkFy8/amazing) `
  - 2: 'Project Name' - _OUTPUT EXAMPLE:_ `amazing `
  - 3: 'Project URL' - _OUTPUT EXAMPLE:_ `https://github.com/OgJAkFy8/amazing `
  - 4: 'Project Name and URL' - _OUTPUT EXAMPLE:_ `amazing : https://github.com/OgJAkFy8/amazing `
- Paste it (**CTRL+V**) anywhere you want

 
## Requirements
- Written in Python v3.x
- The following modules need to be imported.
  1. requests
  1. pyperclip
  1. time 
  1. requests
  1. os





 