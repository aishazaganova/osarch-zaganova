# Lab 9 — The help-system scavenger hunt

Machine: Windows 11 guest
Date:10.12.2026

\# Lab 9 — The help-system scavenger hunt



\## Q1

\*\*Answer:\*\* cmdlet 'Stop-Service', parameter 'Force'

\*\*Path:\*\* `Get-Command \\\\\\\*service\\\\\\\*` → `Get-Help Stop-Service -Examples` → `Get-Help Stop-Service -Parameter Force`



\## Q2

\*\*Answer:\*\* Get-Command -Noun Process

\*\*Path:\*\* `Get-Help Get-Command` → `Get-Command -Noun Process`



\## Q3

\*\*Answer:\*\* 1) parameter 'Recurse' 2) parameter 'Depth'

\*\*Path:\*\* 'Get-Help Get-ChildItem -Examples' --> 'Get-Help Get-ChildItem -Parameter Recurse'; 'Get-Help Get-ChildItem -Parameter Depth'



\## Q4

\*\*Answer:\*\* cmdlet 'Get-ChildItem', parameter 'Hidden'

\*\*Path:\*\* 'Get-Help Get-ChildItem -Examples' --> 'Get-Help Get-ChildItem -Parameter Hidden'



\## Q5

\*\*Answer:\*\* 1)'Where-Object' 2)'ForEach-Object' 3)'Sort-Object'

\*\*Path:\*\* 'Get-Help Get-Command' --> 'Get-Command -Name ?'; 'Get-Command -Name %'; 'Get-Command -Name sort'



\## Q6

\*\*Answer:\*\* cmdlet 'Get-Content', parameter 'Tail 10'

\*\*Path:\*\* 'Get-Help Get-Content' --> 'Get-Item -Path C:\\Users\\Lenovo\\LineNumbers.txt (your path) | Get-Content -Tail 10'



\## Q7

\*\*Answer:\*\* 1) Short description 2) Long description

\*\*Path:\*\* 'Get-Help about\_Comparison'



\## Q8

\*\*Answer:\*\* 'NonpagedSystemMemorySize'

\*\*Path:\*\* 'Get-Help Get-Process -Examples' --> 'Get-Process winword, explorer | Format-List \*'



\## Q9

\*\*Answer:\*\* Get-Process | Sort CPU -descending | Select -first 5

\*\*Path:\*\* Get-Process | Sort CPU -descending | Select -first 5



\## Q10

\*\*Answer:\*\*

\*\*Path:\*\*



\## Q11

\*\*Answer:\*\*

\*\*Path:\*\*



\## Q12

\*\*Answer:\*\*

\*\*Path:\*\*



\## Q13

\*\*Answer:\*\*

\*\*Path:\*\*



\## Q14

\*\*Answer:\*\*

\*\*Path:\*\*



\## Q15

\*\*Answer:\*\*

\*\*Path:\*\*



## What did not work the first time

At least one thing. What I saw, what it turned out to be, what I did about it.

## Evidence

* [evidence/](evidence/) — one line per file on what it proves

