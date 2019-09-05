This is where I got this info: https://samsuresh.net/bulk-rename-files-in-mac-with-specific-pattern-using-csv-file/

**What you will need:**
Folder with files
sheets/excel
BBeit
Terminal in Mac

**Get list of current file names into sheets**
1. drag and drop your folder into bbedit to get list of file names to copy that into Google sheets.

**Setup file names in sheets**
2. In column A have your old file names starting in row 1, then on column two-place new file names with extensions: so oldname.html and newname.html 
in the third column type: =Concatenate(A1,";",B1) and apply to all.

**Create CSV**
3. Copy+Shift+Paste this into a new sheet and download as CSV naming it "myfile.csv" Paste into your folder root where you need to rename your files.

**Terminal**
4. in Terminal CD to your folder (type CD + space and drag and drop folder into terminal press enter)

**Scripts**
5. Copy paste this and press enter: perl -pi -e 's/\r\n/\n/;' myfile.csv
then 
Copy paste this and press enter: while IFS=\; read old new; do mv "$old" "$new"; done < myfile.csv
 
Done
