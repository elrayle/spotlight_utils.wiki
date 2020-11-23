## Scripts for Creating Custom Calculated Fields

To use these scripts...

* Copy `scripts/data_studio.rb` to the `scripts` directory in your Spotlight app
* Run rails console: `bundle exec rails c`
* Load the script: `load 'scripts/data_studio.rb'` ([code](https://github.com/elrayle/spotlight_utils/blob/master/scripts/data_studio.rb))
* Get code to use in datastudio:
   * `DataStudio.exhibits_field`
   * `DataStudio.admin_pages_field`

See more info about each script below.

### Grouping all pages for each Exhibit

![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png) **_You will need to re-run this script and update the filter whenever a new exhibit is published._**

Create a calculated field such that there is a named value that collapses all pages under the parent exhibit page.

To setup the field in [datastudio](https://datastudio.google.com/):
* click any widget that uses data
* select DATA tab on right
* click ADD A FIELD
* set Field Name to **Exhibits**
* set Formula to the results of `DataStudio.exhibits_field` ([code](https://github.com/elrayle/spotlight_utils/blob/master/scripts/data_studio.rb))

Example:

```
CASE
WHEN (REGEXP_MATCH(Page, '.*vintage-vision.*')) THEN "Vintage Vision"
WHEN (REGEXP_MATCH(Page, '.*summers-yield.*')) THEN "Summer's Yield"
WHEN (REGEXP_MATCH(Page, '.*union-made.*')) THEN "Union Made"
ELSE "Unpublished"
END
```
![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) `Unpublished` is a catch all for all pages that are either unpublished exhibits, exhibit-dashboard pages, and other edit related pages.

### Grouping Admin Pages

Create a calculated field such that there is a named value that collapses the admin pages based on their path.


![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png) _**I tried to capture all admin pages and editing pages.  It is possible that some were missed.**_


![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png) **_I tried not to be too broad in the capture to avoid including some exhibit public pages.  For example, if there are public pages with names similar to the admin pages, the regex might gather those too. (e.g. '.*dashboard.*' will correctly match `/dashboard` which is the exhibit's dashboard and will incorrectly match `my_exhibit/about/creating_dashboards` which is an About page named Creating Dashboards.  I tried to make the regex tight enough to minimize the likelihood that this will happen._** 


To setup the field in [datastudio](https://datastudio.google.com/):
* click any widget that uses data
* select DATA tab on right
* click ADD A FIELD
* set Field Name to **Admin Pages**
* set Formula to the results `DataStudio.admin_pages_field` ([code](https://github.com/elrayle/spotlight_utils/blob/master/scripts/data_studio.rb))

Example:  (_Use the script as the example may not be updated when the script is updated._)

```
CASE
WHEN (REGEXP_MATCH(Page, '.*dashboard.*')) THEN "Dashboard"
WHEN (REGEXP_MATCH(Page, '.*/edit')) THEN "Edit"
WHEN (REGEXP_MATCH(Page, '.*/edit#.*')) THEN "Edit Tabs"
WHEN (REGEXP_MATCH(Page, '.*/edit/.*')) THEN "Edit Item"
WHEN (REGEXP_MATCH(Page, '.*/users')) THEN "Users"
WHEN (REGEXP_MATCH(Page, '.*/admin_users')) THEN "Admin Users"
WHEN (REGEXP_MATCH(Page, '.*custom_fields.*')) THEN "Custom Fields"
WHEN (REGEXP_MATCH(Page, '.*custom_search_fields.*')) THEN "Custom Search Fields"
WHEN (REGEXP_MATCH(Page, '.*catalog/admin.*')) THEN "Item Curation"
WHEN (REGEXP_MATCH(Page, '.*resources/new.*')) THEN "New Item Curation"
WHEN (REGEXP_MATCH(Page, '.*/new')) THEN "New Item Curation"
WHEN (REGEXP_MATCH(Page, '.*tags')) THEN "Tag Curation"
WHEN (REGEXP_MATCH(Page, '.*searches')) THEN "Browse Curation"
WHEN (REGEXP_MATCH(Page, '.*feature')) THEN "Feature Curation"
WHEN (REGEXP_MATCH(Page, '.*feature#add-new')) THEN "Feature Curation (new)"
WHEN (REGEXP_MATCH(Page, '.*about')) THEN "About Curation"
WHEN (REGEXP_MATCH(Page, '.*about#add-new')) THEN "About Curation (new)"
ELSE "Public Pages"
END
```

![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) `Public Pages` is a catch all for all pages didn't match one of the admin page groups.