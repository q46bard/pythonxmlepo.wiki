Welcome to the pythonxmlepo wiki!

Hi All,

I have a very capable and extremely helpful Python script. The script perfroms the following:
1. Parses XML files from McAfee HBSS ePO. These XMLs are firewall and IPS policies.
2. Generates an output in CSV format used to create automated trouble reports

There are several things I would like to accomplish with the script, though, as is now, it does enough to get the job done.
First, I want to add the Last Modifying User Name to the output CSV.

Then, roughly, the following can be incorporated:
Git Hub Help with Python Script
1.	Add the Last modifying user name value 
2.	Set to run with no parameters (options)
a.	Options from batch script
3.	Set to run by date since  (options)
4.	Set to run by group rule  (options)

Long-term updates
1.	IPS
a.	Process Name
b.	Executable=Process Path
c.	Advance Parameters
2.	Parse VSE XML
3.	Parse Solidcore MAC XMLs
4.	Convert Python script to PowerShell
5.	Create stand-alone XML editor
6.	Convert CSV back to XML
a.	Allow edits of CSV
b.	Convert back to XML for import into ePO
