# Querybook 2022 Update

Following are the top new features we have added during the year 2022:

- **Query Search**: Query executions are searchable now.
- **UDF Creator**: Custom UDF plugin can be added to let users add UDFs easily in the query editor.
- **Schedules Page**: Users can see all their scheduled DataDocs in a central place now.
- **Dynamic Result Size**: Dynamically configure how many rows of results to display on the UI.
- **Table Uploader**: Create tables from query execution results or file uploads.
- **Customized Tags**: Annotate tags with features like color, tooltip, icon, rank and etc.
- **List V2**: Added nested lists, full page view, and more collectible types.
- **Automatic Query Limit**: A limit clause will be added to a select query without limits.
- **Live Syntax Check**: Validate query syntax and show errors in realtime.
- **Query Transpiler**: Transpile queries between different languages like Presto and SparkSQL.
- **Dag Exporter**: Export a DataDoc as a DAG to systems like Airflow.
- **Customized Schedule Notification**: Scheduled Docs can send notifications to custom Slack alias or email addresses.
- **Event Logging**: Provides instrumentation support for logging client action events and API events.
- **Run All Cells**: Run all query cells in a DataDoc.

## Feature highlights

### Query Search
Users can search query executions by statement type, query engine, and runner. Can also put multiple tables to see how they are used together.

![querysearch](https://user-images.githubusercontent.com/8308723/210852200-1e62e33c-20d9-4911-a911-e9196627bb35.png)

### UDF Creator

If your query engine supports UDFs/Stored Procedures, you can use the custom UDF plugin to let users add UDFs easily in the query editor. The UDF editor in Querybook allows users to quickly create UDFs by filling out a form.

![image](https://user-images.githubusercontent.com/8308723/210851272-10401ba1-999b-40cc-881c-eb4c58effe75.png)
![image](https://user-images.githubusercontent.com/8308723/210851539-84675998-bafa-4af6-b3db-651c6bd819f6.png)

### Schedules Page

We added a new page to display all your data docs.

![scheduled1](https://user-images.githubusercontent.com/8308723/210852431-fe412b26-6778-4342-8acb-0d6b0993f0bf.png)

By default, it only shows the scheduled docs, from where you can view and manage the schedules and their run history.

![scheduled2](https://user-images.githubusercontent.com/8308723/210852473-1084ee38-a5e3-4e27-829a-b066b6cea882.png)

You can also filter or view all the data docs you own.

![scheduled3](https://user-images.githubusercontent.com/8308723/210852484-9d8e3eaf-663d-4d9c-98c0-a713b854f9bb.png)


### Dynamic Result Size
Users can now dynamically configure how many rows of results they want to see on the frontend.

![resultpreview1](https://user-images.githubusercontent.com/8308723/210852561-80ac1dcc-7d2a-4942-8da1-ac9b6e04e96f.png)

They can also apply this limit for charts, in which case if it is higher than the default limit, only the chart data would be fetched.

![resultpreview2](https://user-images.githubusercontent.com/8308723/210852582-deb49f3b-e04c-4f5a-903d-c382cda9a2f9.png)


### Table Uploader
Users can create and upload a table from a query execution result or a file.

Upload from query execution

![tableupload1](https://user-images.githubusercontent.com/8308723/210852655-5ab82e02-a444-4890-8e8c-38fc1815ff7d.png)

Upload from sidebar

![tableupload2](https://user-images.githubusercontent.com/8308723/210852675-35629f7c-95d1-4ad1-a587-fe6d6c4a5419.png)


Select source (can be query execution as well)

![tableupload3](https://user-images.githubusercontent.com/8308723/210852702-5b270b8a-1094-4221-9552-363af902c7e4.png)

Fill out table details

![tableupload4](https://user-images.githubusercontent.com/8308723/210852721-4a6cfbbc-0bfe-47cb-bcad-77736d7bae30.png)

Upload

![tableupload5](https://user-images.githubusercontent.com/8308723/210852745-cfb76ad3-aff9-4151-8d6c-ae94f67dfd7f.png)



### Customized Tags
Added ability to annotate tags with the following features:

 * Color
 * Tooltip
 * Icon
 * Rank
 * Admin (Only admin can edit)

![tag1](https://user-images.githubusercontent.com/8308723/210852855-e294c749-1caa-42fc-83d2-16578d130d10.png)


You can edit tags by right-clicking (only the ones you are allowed to)

![tag2](https://user-images.githubusercontent.com/8308723/210852882-316ce672-2c7e-439a-80f5-9268d56e1d20.png)
![tag3](https://user-images.githubusercontent.com/8308723/210852901-d1aa1dea-a8d5-4aac-bf7a-ffc08e655fe6.png)


### List V2
Updated the List feature with

 * Full page view
 * Nested lists
 * Public lists
 * Add custom descriptions to each list item
 * Share ith R/W permissions

<img width="1216" alt="listv2" src="https://user-images.githubusercontent.com/8308723/210852938-541dbf27-b0bc-4370-9b8a-865383406dfb.png">


### Automatic Query Limit
If a select query doesn't have a LIMIT clause, Querybook will add a default one for it automatically. Querybook will also tell users if the number of rows returned has reached the limit. Users can turn it off by selecting the `none` option.

![querylimit](https://user-images.githubusercontent.com/8308723/210852968-8b6eb92d-d743-4ddf-b334-a3cf4b44ecf7.png)


### Live Syntax Check
Check the query syntax and show the errors in realtime. The only default support right now is Presto/Trino.

![syntax](https://user-images.githubusercontent.com/8308723/210853134-2dae0452-a451-411a-9cd7-c3d74c390753.png)


### Query Transpiler (Experimental)
Users can now transpile queries between Presto and SparkSQL.

![transpile](https://user-images.githubusercontent.com/8308723/210853298-a29d894b-f2e4-4b9e-a20f-da3453cbe7d0.png)
![transpile2](https://user-images.githubusercontent.com/8308723/210853320-dd273f7b-6f83-4afe-8eaf-399dfd5bf75c.png)


### Dag Exporter (Experimental)
You can add a dag exporter plugin for your dag system to allow users to export a DataDoc as a dag to your dag system.

![dag1](https://user-images.githubusercontent.com/8308723/210853375-1ec00cc8-4c11-4230-94ad-90f3527d5f97.png)
![dag2](https://user-images.githubusercontent.com/8308723/210853397-46943ead-06c2-4b99-84d8-9c177e23dd60.png)
![dag3](https://user-images.githubusercontent.com/8308723/210853404-041d37de-e45b-42a4-a87e-6dff9ab85936.png)


### Customized Schedule Notification
 * Users can add a separate notification section for each notify type in the schedule form
 * For each notify type, it will have a "Notify To", where users can put either multiple email addresses or slack channels/ usernames
 * The scheduled datadoc will be always run by the datadoc owner

![notification1](https://user-images.githubusercontent.com/8308723/210853570-95dded5d-7e5c-4ab4-9d84-7412a6411a3f.png)
![notification2](https://user-images.githubusercontent.com/8308723/210853610-665980b9-214b-413d-83d9-9b749d50e811.png)


### Event Logging (Experimental)
Added support for event logging with some built-in loggers. Admins can add other loggers through the plugin system.

`DBEventLogger` output example

![eventlogging](https://user-images.githubusercontent.com/8308723/210853642-71f0cc00-a415-4a60-80ae-56c805a779fd.png)

### Run All Cells
Users can now run all query cells of a DataDoc in sequence, like the manual run of a schedule.

![runall](https://user-images.githubusercontent.com/8308723/210853669-7a8e3403-094f-4ad2-abf0-27dd79695570.png)


## Small Feature Improvements/Bug Fixes

- Support embedding of DataDocs in external Applications, like Linkedin [Datahub](https://github.com/linkedin/datahub)
- Replaced D3 with React-flow
- Manually refresh a table from metastore
- Added column filtering to toggle which columns to show
- Template variables support for ad-hoc query
- Sync table/column descriptions from metastore
- Added icon for table partition keys
- Show deactivated user with different UI
- Added syntax highlight/copy to markdown code
- Syntax highlighting for templated queries
- Added schema filtering for table search
- Added task to auto-disable unused scheduled docs
- Ability to sort templated variables
- Warnings when dropping tables
- Search table with their exact name would auto open the table
- Autosuggest would now add quotes around columns and tables when needed


