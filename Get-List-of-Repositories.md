Get a list of the public repositories in a user's Github account.
[Get-ListOfRepositories](https://github.com/OgJAkFy8/feathered-boa/tree/main/Get-ListOfRepositories)

### Uses Python v3
  The program uses a the **requests** module to call the Github API.  The output is based on the menu item selected which is pasted to the clipboard.

### Modules Required
  The following modules need to be imported.
  1. requests
  1. pyperclip

### Usage
  Run the program 
  Select the output format, based on the menu options.
  - 1: 'Markdown Name w/Link' 
    - _EXAMPLE:_ [amazing](https://github.com/OgJAkFy8/amazing) 
  - 2: 'Project Name'
    - _EXAMPLE:_ amazing 
  - 3: 'Project URL' 
    - _EXAMPLE:_ https://github.com/OgJAkFy8/amazing 
  - 4: 'Project Name and URL' 
    - _EXAMPLE:_ amazing : https://github.com/OgJAkFy8/amazing 
 