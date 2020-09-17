Hello! We are proud to outline below our intentions behind useCloudFS, a React.js hook that will allow developers to add any cloud platform to their app in one line. This project is completely new, but our intentions are to publish a relatively final version of this project to NPM by the end of the semester. Keep this in mind as you read on, as we have set our goals to fit this timeline.

## Why is it needed? (Preface)

At the moment, there are many different cloud platforms available to web developers, all offering the same core set of functionality. In no particular order:
- storage
- database
- authentication
- hosting

Unfortunately, each platform has their own set of APIs, causing developers to unnecessarily tie themselves to their cloud provider.

## What will useCloudFS do?

The immediate advantage of useCloudFS is that it gives a platform agnostic way to use cloud storage. This means switching cloud platforms requires very few changes to the front end code.

However, the main focus of our project is to offer bonus storage features that storage APIs alone cannot offer. In particular:
- Dynamic, arbitrary depth, folder nesting
    - Storage platforms use data structures that don't support empty folders
    - Sometimes have an impractically low folder nesting limit
    - We will overcome this by using the bundled database to store folder structure in a flattened format
- Folder + File querying
    - Since folder structure is saved to the database, we can offer powerful folder / file search queries
- Folder level read / write access control
    - Storage APIs have several ways to implement read / write permissions, but significant implementation is needed to create an intuitive read / write protected file system
- File tree view with realtime updates
    - Creating a file tree view requires many read operations, which are more expensive with Storage pricing than with Database pricing
        - Since we use a database to support folder structure, we can generate these file trees for cheaper in the long run
    - Storage platforms do not offer **any** way to get updates when files are added or removed, so repeating the file tree operation on an interval would normally be the only way to implement this
        - Cloud databases usually offer ways to subscribe to changes, we can add this functionality at little to no cost

## Why is it needed?

## Sub Systems

## Milestones

## Team Management