## Filter to Include only Published Exhibit Pages

In datastudio:
* Select menu Resource -> Manage filters
* Click + ADD A FILTER
* Set Name to Published Exhibits filter
* Set filter to...

```
    Exclude    Published Exhibits    In    Home,Unpublished
```

![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _You can generate the list of pages to ignore using script:_

```
DataStudio.published_exhibits_filter
```

![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _Exhibits is a custom field.  See [Data Studio: Add Fields - Grouping all pages for each Exhibit](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-all-pages-for-each-exhibit) for how to set up this field._

## Filter to Exclude Admin Pages

This effectively excludes admin pages (e.g. exhibit dashboard pages, edit pages, etc.)

In datastudio:
* Select menu Resource -> Manage filters
* Click + ADD A FILTER
* Set Name to Exclude Admin Pages filter
* Set filter to...

```
    Exclude    Admin Pages    In    Dashboard,Edit,Edit Tab,Edit Item,Users,Admin Users,Custom Fields,Custom Search Fields,Item Curation,New Item Curation,New Exhibit Curation,Tag Curation,Browse Curation,Feature Curation,Feature Curation (new),About Curation,About Curation (new)
```

![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _You can generate the list of pages to ignore using script:_

```
DataStudio.exclude_admin_pages_filter
```

![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _Admin Pages is a custom field.  See [Data Studio: Add Fields - Grouping Admin Pages](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-admin-pages) for how to set up this field._


