Process jobs concurrently by invoking this function. You specify the amount of jobs, the records to use, and the command to perform on the record. This function automatically balances items based on the amount of jobs specified. To keep track of specific job output use the variable for the job number: `$x`. Cleans up jobs when it's done. Designed to use a cache directory to carry data in and out of jobs, see example below. Stopwatch automatically times and displays duration of your jobs.

Use (`$myjobvar`) in every command expression, this represents a single item in your record array.

The variable for a specific running job number is ( `$x` )

**Params:**

**-Jobs**  _(how many jobs to create)_

**-int_records** _(numeric value) ex: (1..100)_

**-exp_records** _(invoke a command to retrieve your records) ex: 'get-content c:\temp\list.txt'_

**-command** _(command to use on your records) ex: '$myjobvar | out-file c:\temp\results_$x.txt -append'_

**-cache_dir** _specify a directory to save processed data. Useful for bringing back in a variable for further processing._

**-replace** replace a variable in your custom command with $myjobvar

ex: 

`$mycustomcommand = '`

`foreach ($listitem in $listitems){`

`$listitem = ([int]$listitem * 5)`

`$listitem = [string]$listitem.replace("9","3")`

`$listitem | out-file $cachedir\results_$x.txt -append}`

`'`

`createEggJob -jobs 5 -int_records $listitems -command $mycustomcommand -cache_dir "c:\temp" -replace "listitem"`

**-path** _variable path to your data, useful if you already declared your data path earlier._

Example:

`createEggJob -jobs 5 -exp_records 'get-content $path' -command $mycustomcommand -path $path`

**-errorlog**_ path to save errors.txt ex:_ `d:\logs`



**Usage Examples:**

**int_records:**

`createEggJob -jobs 6 -int_records (1..450) -command '$myjobvar | out-file c:\temp\results_$x.txt -append'`
_resultant output is 6 text files with numbers from 1 to 450 distributed evenly between all 6 files written concurrently._

**exp_records:**

`createEggJob -jobs 15 -exp_records 'get-content c:\temp\list.txt' -command '$myjobvar | out-file c:\temp\results_$x.txt -append'`
_resultant output of data lines in list.txt are evenly distributed to 15 text files written concurrently._

Command is more than one line? Create a variable with your command as a string in single quotes and pass the variable to command, just make sure to include `$myjobvar` where necessary. Your custom commands can be as long and as complicated as you want.

example:

`$mycustomcommand = '`

`$myjobvar | $line1`

`$myjobvar | $line2`

`$myjobvar | $line3`

`'`

`createEggJob -jobs 4 -exp_records 'get-content c:\temp\list.txt' -command $mycustomcommand`

Use a cache directory to store variable data that's been processed, in the example below I fetch the data of all the jobs and bring it into one variable. I specified the result file and appended the job number variable in my custom command and I can reasonably assume all of the output files will be called results_<job_number>.txt

example:

`createEggJob -jobs 5 -exp_records 'get-content c:\temp\list.txt' -command $mycommand -cache_dir "c:\temp"`

`$mycommand = '`

`$myjobvar | out-file $cachedir\results_$x.txt -append`

`'`

`$cachedir = "c:\temp"`

`$results = Get-ChildItem $cachedir | where-object {$.name -like "*results*"} | foreach{get-content -path ("$cachedir" + $_.Name)}`

Benchmark on 4 core processor
script run:

`$paths = Get-ChildItem -Path C:\ -Recurse -Directory -Force -ErrorAction SilentlyContinue | Select-Object FullName`

    $command = '
    $myitems = Get-ChildItem c:\users\public\$myjobvar -Recurse -Force -ErrorAction SilentlyContinue
    foreach($it in $myitems){
    $it | export-csv c:\temp\dir_$x.csv -append 
    }
    '

  `  $command ='`
    `$measure = (Get-ChildItem c:\users\public\$myjobvar -Force -ErrorAction SilentlyContinue | Measure-Object -Property `
    `Length -Sum) `
    `$sum = $measure.Sum`
    `$count = $measure.Count `
    `[pscustomobject]@{`
    `Name = $Measure.Name`
    `FileCount = $measure.Count`
    `SizeMB = ([math]::round(($sum/1MB),2))`
    `}| export-csv c:\temp\dir_$x.csv -append '`


`    $command ='`
    `$measure = (Get-ChildItem c:\users\public\$myjobvar -Force -ErrorAction SilentlyContinue | Measure-Object -Property 

`createEggJob -jobs 16 -int_records $paths -command $command -errorlog "c:\temp" -path "c:\temp"`

4 jobs: Time elapsed: 00:03:56.0827179 
8 jobs: Time elapsed: 00:03:19.1374351 : -37 seconds
16 jobs: Time elapsed: 00:02:57.5232323: -22 seconds