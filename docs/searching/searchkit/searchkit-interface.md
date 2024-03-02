# The SearchKit Interface

## 🔍 Search for
### Search for
An entity is a technical word for a 'thing'. In most cases the 'thing' (entity) you want to search for will be something like a Contact, a Contribution, etc. You start your search by selecting the entity you want to search for, or one of the several you want to find.
The first thing to will do on the "Search for" tab is choose your base entity. It will very often be a Contact, but can be any entity CiviCRM knows about.
![Screenshot showing SearchKit - Search for](../../img/searchkit_searchfor.png)

### With (optional), With (required), Without
Once you have selected your first entity, you may additional entities if you need information that is not included in your base entity. For example, you might start with contacts and then add contributions.
The additional entity's rows are joined to the existing rows from the starting entity and any other previously joined entities in one of three ways: **With (optional)** / **With (required)** / **Without**.
Which option is chosen to join the entities affects not only the amount of information returned, but how many and which rows are returned. Sometimes you might join to additional entities just in order to restrict the rows, such as getting just the contacts who have bought tickets for the Annual General Meeting, or all those who have not yet bought tickets. 
#### With (optional) 
This selection treats the new entities as optional. Even if there is not a match, the rows from the earlier entity or entities will still be returned in the results.
Contacts **With (optional)** Contact Addresses will return a row for a Contact that has no addresses, and all of that row's Contact Addresses fields will be empty/NULL.
![Screenshot showing SearchKit - With (optional)](../../img/searchkit_with-o.png)

#### With (required) 
This selection only returns rows in your search if there exists an additional entity for the earlier entity or entities in the search. For example, Contacts **With (required)** Contact Addresses will not return any rows for Contacts that do not have addresses, but does return a row for every combination of Contact and one of its addresses.
![Screenshot showing SearchKit - With (required)](../../img/searchkit_with-required.png)

#### Without
This selection only returns rows where the earlier entity or entities have no matching row in the new entity. For example, Contacts Without Contact Addresses will return a row for each Contact that has no Contact Address.
![Screenshot showing SearchKit - Without](../../img/searchkit_without.png)

### Group By
“Group By” is a feature that lets you organise data around one or more common elements of the entity selected. Upon executing the search, the results will display in one row per value of the “Group By” fields selected. 
For example, searches of Contacts allow you to group results by Created Date, Contact Subtype, and Location information among other options. Searches of Contributions allow you to group results by Contribution Date, Amount, and Payment Method among other options.
![Screenshot showing location of SearchKit Group by by option](../../img/searchkit_groupby.png)

The “Group By” feature is ideal for analysing patterns and relationships within your data, such as counting, totalling or averaging numeric information or concatenating data in other fields.
For example, if you're looking at contacts and their addresses, you can group the results by Country.
![Screenshot showing selection of the field "Country" for grouping](../../img/searchkit_groupby_2.png)
In this use case, the results will display a count of contacts per Country, as search results display one row per element selected.
If you add more than one “Group By” option, additional rows will display upon clicking “Search” for the elements selected. For example, if you group results of your search by Country and “Address (primary) State/Province”, one row will display for each State/Province of data in the system. 
You can drag search result columns left or right to change to display of the columns. If you change the order of the columns, you will need to click “Search” again for your results to display.
#### Addresses, emails & phones are a bit magic - that's mostly good

Normally a contact has a primary address, a primary email and a primary phone. We know there is only one

of each of these and they are really useful so you can include them without having to join in an address table. However,

if you DO include an address join you will see both fields from the 'Contact Entity' (primary

country) and the joined address and you need to match the field you pick up with the 'Entity name'

(ie what is in the box next to Required). Here 'Contact Addresses' are the non-primary ones

joined in and 'Address (primary) Country' is the primary address
## ∇ Filter Conditions
Having built a search results set based on your initial Entity selection and additional Entity selections using [With/Without](#With-(optional),-With-(required),-Without). You may now use Where and Having to further filter and manipulate your results.
### Where
Where is used to filter the data in the result set. It filters data in the database, before returning it to SearchKit. To filter it after being returned from the database, use [Having](#Having).
![Location of SearchKit Where clause](../../img/searchkit_where.png)
There are four main components: 
1. the field you want to compare, 
2. the operator, 
3. whether to compare with a value or another field, and
4. the value (or field) to compare against. 
![Parts of the SearchKit Where clause](../../img/searchkit_where_2.png)

In general, the operators are the same as the similarly-named arithmetic or SQL operators. Here are a few tips:

- `Matches Pattern` will match a regular expression pattern.
- `Is Like` matches a complete field, so you usually want to use it with wildcards if you want to find parts of the field, like `%search term%`.
- `Contains` is useful for searching in serialized fields (fields that store multiple values together, such as Contact Subtype which could be `Parent`,`Volunteer`,`Staff`). It matches only a full value like `Parent`, not parts of a value.
- Negated operators such as `Not Like`, `≠` or `Doesn't Contain` won't match NULL fields that have no value. They only match fields that have a value and the value doesn't match the criteria. If you want NULL fields as well, you can search for `≠ searchterm` OR `Is Empty`.

Here is an example that shows only contacts whose email ends in '.gov':
![Screenshot: WHERE primary_email CONTAINS VALUE '.gov'](../../img/searchkit_where_gov.png)
Here is an example which includes contacts whose the primary email address is not the same as their billing email.
![Screenshot: WHERE primary_email IS NOT EQUAL TO billing_email](../../img/searchkit_where_ene.png)

### Having
Having is used to filter the data in the result set. Unlike Where, which filters data before it is returned from the database, Having filters the results displayed in the table. This allows filtering of aggregate data or transforming field values.

![Location of SearchKit Having clause ](../../img/searchkit_having.png)

For a discussion of the comparison operators, see [Where](#Where) above.

You will note a significant difference in the fields available in Where vs Having. In Where, you can select any field that is in the CiviCRM database. In Having, you can only select fields that you have included in the results.
![Screenshot showing that fields are limited by results in the Having section](../../searchkit_having_field_list.png)
## Select Fields

## Configure Settings
### Description
### Expires
### Tags

## Query Info
### API
### SQL
## Add +
### Smart Groups
### Displays
One search can have many Search Displays - although most often you will have zero or one. Search Displays are where you configure things like links, specify fields to be editable or change the title of fields.

Your Search must have a search display if you want to add a Form.

## Search
Click the Search button to preview and refresh your search results. 
You must explicitly use the search button whenever you want to see results. The results display will be cleared each time you make a change to the settings.
![Screenshot showing search button](../../searchkit_searchbutton.png)
## Actions
One of the ways to gauge the power of a constituent management system is by how quickly you can take action from viewing search results. CiviCRM makes it easy for you to complete a variety of actions directly from your results screen. The actions available will vary depending on the type of information you are searching for. For full details see the [[Search Results Actions page]].
![Screenshot showing Actions button](../../searchkit_actions.png)

----
Including contributions from: Joe Murray, AlainB, Tycho77, sarafg, eileen, Eileen McNaughton, larssandergreen, Marcoh, Jonthequaker, genadellett, guyiac, 