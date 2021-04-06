## Search a file for a string and replace it 
[Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile-GUI/Replace-TextInFile.pyw) is like the [Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile/Replace-TextInFile.py) version, but with a GUI windows for entering the filename and search and replace string.

**NOTE:** _This does not handle "Tabs" like the console version._ 
If you need to replace a tab or newline, use [Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile/Replace-TextInFile.py)

### Search and Replace 
- Search for the given string in file and replace that string with something else. 
- The original file is left intact and a new file is created with a timestamp to the second, for multiple testing

***
 
#### INPUT 
- The "Example" file formatting is a comma-delimited text file.
``` 
open,BeverageId,Served,TASTE,BEER_NAME,BREWERY_NAME,STYLE,ABV,LOCATION_CITY,STATE_COUNTRY,close
(',1,On Tap,Light & Crisp,Big Wave, Kona Brewing,American Blonde Ale,4.40%,Honolulu, HI,)
(',2,On Tap,Light & Crisp,Blue Moon, Molson-Coors,Belgian Witbier,5.40%,Golden, CO,)
(',3,On Tap,Light & Crisp,Bud Light, Anheuser-Busch,American Light Lager,4.20%,St. Louis, MO,)

``` 

#### INPUT variables
![Search And Replace filled out](https://github.com/OgJAkFy8/feathered-boa/blob/main/.repofiles/SearchAndReplaceFilledout.png)


#### OUTPUT to new file
- The console will display the new filename: Example-154149.txt

**Before:**  
![Before search and replace](https://github.com/OgJAkFy8/feathered-boa/blob/main/.repofiles/SearchAndReplaceBefore.png)  

**After:**  
![After search and replace](https://github.com/OgJAkFy8/feathered-boa/blob/main/.repofiles/SearchAndReplaceAfter.png)  


***

#### LINKS
- [Replace-TextInFile](https://github.com/OgJAkFy8/feathered-boa/blob/main/Replace-TextInFile-GUI/Replace-TextInFile.pyw) Search and Replace - GUI
