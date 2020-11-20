## Filter to Include only Published Exhibit Pages

In datastudio:
* Select menu Resource -> Manage filters
* Click + ADD A FILTER
* Set Name to Published Exhibits filter
* Set filter to...

```
    Exclude    Exhibits    In    Home,Unpublished
```

_NOTE: Exhibits is a custom field.  See [Data Studio: Add Fields - Grouping all pages for each Exhibit](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-all-pages-for-each-exhibit) for how to set up this field._

## Filter to Include Only Public Page

This effectively excludes admin pages (e.g. exhibit dashboard pages, edit pages, etc.)

In datastudio:
* Select menu Resource -> Manage filters
* Click + ADD A FILTER
* Set Name to Include Public Pages filter
* Set filter to...

```
    Include    Admin Pages    In    Public Pages
```

_NOTE: Admin Pages is a custom field.  See [Data Studio: Add Fields - Grouping Admin Pages](https://github.com/elrayle/spotlight_utils/wiki/Data-Studio%3A-Add-Fields#grouping-admin-pages) for how to set up this field._


