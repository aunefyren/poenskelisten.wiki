> [!WARNING]  
> The option to do this was removed after version v2.0.9

If you are upgrading to v2.0.0 and wish to keep your database, there are some manual steps required. I have created a script which should properly preare your data, but it might not be perfect. This project is fairly small, so if anyone is having issues, feel free to message me. 

I created this guide from the perspective of Windows, but it should work on any OS. Just translate words in the guide like folder to directory, and Powershell to terminal and so on. Some contextual changes are also required, like binary files on Windows having `.exe`, but on Linux having nothing...

## Export your current database to a `.sql` file. 

I use PHPMyAdmin as a front-end manager of my database, so this is fairly easy for me. I go to the database within PHPMyAdmin -> `Export` -> `Type: Quick export` -> `Format: SQL` -> `Export`. This should give you a `.sql` file. 

This is the data we will migrate.

## Have a working release of v2.0.0

We will use Pønskelisten v2.0.0 to upgrade the file we created earlier. It is not ideal to use Docker to do this, so I would download a release just to do this.

I downloaded the `windows-amd64` zip from the [release](https://github.com/aunefyren/poenskelisten/releases/tag/v2.0.0).

- Open the `.zip` of the release and place it into a folder of your choosing.
- Within that folder containing your new files, create an additional folder named `files`.
- Move your `.sql` file to the `files` folder. 
- Rename the `.sql` file to `db.sql`.

## Run the migration script
Move to the folder containing your downloaded release within a terminal like CMD or Powershell. Now, start the executable with the migration flag:

```
.\poenskelisten.exe --upgradetov2 true
```

The script should not give any explicit errors, and end with a line like this:

```
2023/12/19 09:22:36 Modification complete. Check './files/db_modified_sql_file.sql'
```

Your `files` folder should now have a new file named `db_modified_sql_file.sql`.

## Import your new database from a `.sql` file. 

Again, I use PHPMyAdmin as a front-end manager of my database, so this is fairly easy for me. 

- First I clean the entire database by dropping the tables (Please have a backup, like the original `.sql` file we made).
- Go the the database within PHPMyAdmin -> `Import` -> `Upload: db_modified_sql_file.sql` -> `Import`.

 PHPMyAdmin gave no errors in my case. 

## That should be it
My database and its previous content is now usable with Pønskelisten v2.0.0

I hope someone who want to do this has success with this method. Feel free to contact me.