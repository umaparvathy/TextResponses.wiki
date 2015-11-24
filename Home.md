Welcome to the TextResponses wiki!

**1. What is menu. Write its importance.**

Menus are a common user interface component in many types of applications. They are required to perform various operations such as settings, search, delete item

**2. What is options menu. When it is activated.**

The options menu is the primary collection of menu items for an activity. It's where you should place actions that have a global impact on the app, such as "Search," "Compose email," and "Settings.”

It is activated when the activity is initialized (onOptionsMenuCreated)

**3. What is context menu. When it is activated.**

A context menu is a floating menu that appears when the user performs a long-click on an element. It provides actions that affect the selected content or context frame.

It is activated when the context menu is registered and created (onCreateContextMenu)

**4. What is the alternative of ActionBarActivity as its deprecated.**

We can use AppCompatActivity.

**SQL Questions**

**1. What is the use of SQlite open helper class in SQLite?**

**Answer:** A helper class to manage database creation and version management.

**2. What is the use of OnUpgrade function in SQLiteOpenHelper class?**

**Answer:** This method is called when the database needs to be upgraded. The implementation should use this method to drop tables, add tables, or do anything else it needs to upgrade to the new schema version.

**3. How to show sqlite database table information in android application what is the best way to do it?**

**Answer:** The best way to show the database table information is using a ListView as it can show multiple rows of data which is similar to the relational database tables.
