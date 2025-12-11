# NJ-Gubernatorial-Election-Script
Python scripts used to extract data for a Tableau visualization of the comparison of the last two gubernatorial election outcomes in New Jersey, 2021 and 2025.

## Tabula-Py Data Retrieval
tabula-py is a library in python that is used to extract data tables from PDF files and is highly customizable. In this project, I was able to retrieve specified data via the [area kwarg](https://tabula-py.readthedocs.io/en/latest/faq.html#i-got-an-empty-dataframe-how-can-i-resolve-it) and used the output to create a [Tableau visualization](https://public.tableau.com/views/NewJerseyGubernatorialElectionResults/Dashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) comparing the results of the most recent elections by county throuhgout the state
