# Importing Contributions using Civi Import

This section outlines the process of importing contributions using Civi Import. It assumes you have installed the Civi Import extension which is shipped with CiviCRM.

!!! tip "Installing extensions"
    If you need more information about installing extensions check [Extensions section](../introduction/extensions.md)

First you will navigate to **Contributions>Import Contributions**. This will take you to where you can start building your contribution import. You will need to have a data file prepared with the donations you would like to import. This could be a file that is provided by a third party or one that was created internally.

![Import contributions](../img/contributions/menu-import.png)

Here you will have to specify some configuration parts for your import.

## First Screen
### Choose Data Source
Here you can specify which data source you are going to use. In this section we will be using the _Comma-Separated Values (CSV)_ option but you can also import from a _spreadsheet_ (.odt or .xlsx files) or from a _SQL Query_.

### Select your file
You can select the file you are going to import from your local computer or your network with the button next to _Import Data File_.

!!! note "UTF8"
    Your CSV file (if you are using that format) needs to be UTF8 encoded if it has special characters, see [Wikipedia definition][utf8] for background.

You also need to specify the field separator used in your file.

!!! tip "Be careful with decimal values"
    Be careful with the import of decimal values in combination with your field separator. In some countries the comma (,) is used as decimal separator and if you then use the comma as field separator as well it will mutilate your amounts. To be on the safe side you might want to use ; as a field separator.

### Import options
Here you select or specify:

* which _contact type_ you are importing the contributions for
* if you are creating _new contributions_ or _updating existing contributions_
* what _date format_ your import file is using
* if you want use a field mapping you have saved in the past you can select one in the _saved field mapping_ select box.

In this case we will import _contact type_ Individuals since these contributions were made by individual people.
Since we are importing new data we will select _insert new contributions_.
In this example we are using the mm/dd/yy _date format_. As we have no saved template of mapped fields we will leave that blank.

![Example screen](../img/contributions/import-first.png)

## Match fields
Once you click continue this will take you to the Match fields page where you can set up the field mapping to match fields in the file to fields in CiviCRM. 

There are a set of rules at the top under _Import to_ that dictate the rules and structure of the import.

* as we selected we are importing new contributions the _Contribution_ box is automatically set to _Create_ and we can not change this
* the _Contribution Contact_ box allows us to select what we are going to do with the contacts that we are importing with the contributions. In this example we selected to update or create contacts but we could also have selected to _match_ existing contacts or _update_ existing contacts
* we selected the _contact _type_ as _Individual_ in the first screen but we could change it here
* we have to specify the _dedupe_ rule used when importing
* we could also import _soft credits_ but we will not in this example.

!!! tip "More background on dedupe and soft credits"
    More background on dedupe rules can be found at [Deduplication](../common-workflows/deduping-and-merging.md).
    More background on soft credits can be found at [Soft credits](soft-credits.md)

Next will be the data mapping section. This is where the fields in the file will be matched up to the CiviCRM fields so they import to the right location in CiviCRM. 
_Column Names_ shows what the fields are in the file and _Matching CiviCRM Field_ will be the corresponding field in CiviCRM. 
You can select _do not import_ if you do not want certain data in the file to be imported.

![Mapping](../img/contributions/mapping.png)

You can also specify a _Default value_ for a field in CiviCRM. This will be used whenever there is no actual data for the field in your input file. You can see in the example we have done this for the _Financial Type_ where we have no data in the file but we use a default value. Note that the field has to exist in the import file but can be empty.

If you are happy with your mapping you can press _Continue_. Remember to tick the box for _Save this field mapping_ if you want to use this mapping again, useful if you need to import more files with the same data layout.

## Preview

You can preview what will happen and click _Import now_ if you are happy.

![Preview](../img/contributions/preview.png)

If your import is successful it will show you how many rows in your file were imported and if not it will show you how many rows had errors.
You can view the detailed results or errors by clicking the _See rows_ link and you will see something like this:

![Results](../img/contributions/results.png)

You can also navigate to the contribution by clicking on the hyperlinked contribution ID number and view a specific contribution to review the imported data.


[utf8]:https://en.wikipedia.org/wiki/UTF-8
