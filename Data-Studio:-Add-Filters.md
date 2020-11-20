## Filter to Include only Published Exhibit Pages

In datastudio:
* Select menu Resource -> Manage filters
* Click + ADD A FILTER
* Set Name to Published Exhibits filter
* Set filter to...

```
    Exclude    Exhibits    In    Home,Unpublished
```

_NOTE: You can generate the list of pages to ignore using script:_

```
DataStudio.published_exhibits_filter
```

_NOTE: Exhibits is a custom field.  See [Data Studio: Add Fields - Grouping all pages for each Exhibit](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-all-pages-for-each-exhibit) for how to set up this field._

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

_NOTE: You can generate the list of pages to ignore using script:_

```
DataStudio.exclude_admin_pages_filter
```

_NOTE: Admin Pages is a custom field.  See [Data Studio: Add Fields - Grouping Admin Pages](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-admin-pages) for how to set up this field._


