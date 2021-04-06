## Search a file for a string and replace it 
[Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile-GUI/Replace-TextInFile.pyw) is like the [Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile/Replace-TextInFile.py) version, but with a GUI windows for entering the filename and search and replace string.

### Search and Replace 
- Search for the given string in file and replace that string with something else. 
- The original file is left intact and a new file is created with a timestamp to the second, for multiple testing

***
 
#### INPUT 
- File formatting is a number a TAB and a number.
``` 
0.04	1
0.05	2
``` 

#### INPUT variables
- In the program change the following lines (4,5,6) to your needs
- We want to replace the TAB with a NEWLINE and a where statement.  

``` 
Input_file = 'Example.txt'              # Filename
replace_what = "\t"                     # Search for a TAB
replace_with = "\n WHERE BeverageId "   # Replace it with a NEWLINE and WHERE BeverageId

``` 

#### OUTPUT to console
- This was mostly added to help with the documentation, but it does serve as a sanity check. 
- Admittedly, it is a little difficult to read with the "TAB" and "NEWLINE". 
``` 
Searching for: "	" in file "Example.txt" and replacing it with "
 WHERE BeverageId ".

New file: Example-154149.txt
``` 

#### RESULT in new file
- The console will display the new filename: Example-154149.txt
- This is what the new file looks like after the replacement has been completed.
``` 
0.04
 WHERE BeverageId 1
0.05
 WHERE BeverageId 2

``` 

***

#### LINKS
- [Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile/Replace-TextInFile.py) Search and Replace 
