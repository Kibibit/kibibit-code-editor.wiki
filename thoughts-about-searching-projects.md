### searching groups
----
Indexing a project needs to be handled carefully. A project might be huge. So we need to try and stay efficient (minimizing the ammount of time and number of files we need to scan to initialize and update), while not being too complicated for the user.

So, these are some of the strategies I thought might help doing that:

#### 1. Ignore some folders as default
   The defaults for `kibibit` should be to ignore all the very **very** common folder names that we don't want to index. If the user want to remove one of those folders, we should show a warning that these folders might be huge and we encourage them not to remove the restriction. We can start with ***npm_modules*** and ***bower_components***. Later, we can add more common ignored folders for other languages.

#### 2. Seperate configuration to two different files
   Basically, we should have **two different settings**:
   - **global configuration** (`kibibit`'s configuration)
   - **project configuration** (which might change from project to project).
   
   `kibibit`'s configuration will include **only positive rules** (ignore X, ignore Y), but a project's configuration should also include **negative rules** (like **don't ignore this folder**) to override the global settings

#### 3. Backup indexing data on github
   Basically, we get a lot of benefits from this, and it shouldn't effect the user too much.
   
>##### pros
   - every new `kibibit` user for that project, <span style="display: inline-block; background-color: yellow; border-radius: 5px; padding: 0 5px">will get the project indexing instantly</span> when he clones the repository. **Only the first user needs to do that hard lifting**
   - <span style="display: inline-block; background-color: yellow; border-radius: 5px; padding: 0 5px">It's easy to allow users to disable it if they don't want that feature</span>. All we need to do is add the indexing file to that project's `.gitignore` and VIOLA! the feature is turned off and indexing is handled locally
   
>##### cons
   - when everything is handled locally, every time a repository is deleted locally and cloned again, `kibibit` will need to index that repository again

### Some general thoughts
- Once a user adds a project for the first time to kibibit (we know that by having the `.kibibit` file missing), we need to prompt him to configure some things. They can basically skip this step, and all the `kibibit`'s defaults will be set. He can uncheck some of the global ignored folders, he can select folders from kibibit to ignore (and also add them to the global configuration with one click)
- The **Search Project** component should tell the user that it is now available (maybe by blinking before moving from disabled to enabled)
- We'll use [Bloodhound](https://github.com/twitter/typeahead.js/blob/master/doc/bloodhound.md) as the component we use for autocomplete server support, and [typehead.js](https://github.com/twitter/typeahead.js) as the autocomplete mechanism on client side
- We can support search even though the project didn't finish indexing! that can be achieved by actually searching the github files on the original branch, and then just indexing the delta files (which will be a lot faster). This means **no autocomplete yet** but at least the user don't need to wait at all, and we can implement this as soon as we implement the integration with `GitHub`

##### new kibibit settings
- ignoredFolders: array of folder paths
- alwaysUseProjectDefaults: skip the popup opened for new projects. Will initialize the project with the settings set in the `.kibibit` file
##### new project settings (will be saved at `./.kibibit`)
- ignoredFolders: same
- whitelistFolders: disable things in `kibibit`'s configuration
##### indexing will be saved in a minified & zipped file (in order to keep that file as small as possible)
- we need to try and make this file as small as possible
- file fields which are searchable:
  - full file path (id)
  - file content
  - maybe lastModified. We can do things like `-lastModified 5` (give you files modified 5 days ago), and `-lastModified <5` (give you files modified in the last 5 days)