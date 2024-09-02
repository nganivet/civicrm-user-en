# Having 

Having is used to filter the data in the result set. Unlike Where, which filters data before it is returned from the database, Having filters the results displayed in the table. This allows filtering of aggregate data or transforming field values.

![having-filter-results-data](../../img/search-kit/having-01-filter-results-data.png)


## Description

You have already built a search results set based on your initial Entity selection and additional Entity selections using With/Without. We can then use Where and Having to further filter and manipulate that results set. You will find both these options in the “Filter Conditions” tab at left.
You will note a significant difference in the fields available in Where vs Having. In Where, you can select any field that is in the CiviCRM database. In Having, you can only select fields that you have  included in the results.

![having-only-fields-from-results](../../img/search-kit//having-02-only-fields-from-results.png)


Once you have chosen the result field you wish to filter on, you will need to select your operator and comparison values.

![having-select-operator](../../img/search-kit/having-03-select-operator-and-comparisons.png)


In general, the operators are the same as the similarly-named SQL operators. Here are a few tips:
* **Matches Pattern** will match a regular expressions pattern.
* **Is Like** matches a complete field, so you usually want to use it with wildcards if you want to find parts of the field, like %search term%.
* **Contains** is useful for searching in serialized fields (fields that store multiple values together, such as **Contact Subtype** which could be **Parent**, **Volunteer**, or **Staff**). It matches only a full value like **Parent**, not parts of a value.


Negated operators such as **Not Like**, **≠**, or **Doesn't Contain** won't match **NULL** fields that have no value. They only match fields that have a value and the value doesn't match the criteria. If you want **NULL** fields as well, you can search for **≠searchterm** or **Is Empty**.


The example below filters the displayed results to show only results where the phone number matches a regular expression describing a particular format.

![having-select-example-match](../../img/search-kit/having-04-match-regular-expression.png)


By reversing it to show results that do not match the pattern we can find records where we may need to fix a phone number.

![having-select-example-not-match](../../img/search-kit/having-05-results-do-not-match.png)


While ‘glob-matching’ (using % or *) can get you a long way, regular expressions are more flexible and powerful and are one of the most powerful tools available for filtering results of any kind. There are many good tutorials online.

Although most often you will filter against a value you provide, you can also compare one field to another field. This example will display rows where the display name and the email address are the same.

![having-06-display-rows-matching](../../img/search-kit/having-06-display-rows-matching.png)

