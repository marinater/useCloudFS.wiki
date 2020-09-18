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

## Sub Projects

| Sub Project    | Details                                                      |
| -------------- | ------------------------------------------------------------ |
| Security Rules | Work related to writing security configurations for each cloud platform |
| Features       | Work related to the client side React code                   |
| Examples       | Work related to showcasing our hook in use                   |
| Publishing     | Work related to packaging our project for NPM                |

## Milestones

| Date  | Milestone              | Details                                                      |
| ----- | ---------------------- | ------------------------------------------------------------ |
| 09/22 | Project Proposal       | Finalize members, goals, and timeline                        |
| 09/22 | Repository Structuring | Create first push that contains all the boilerplate folder structure, testing framework, and configure GitHub CI/CD testing<br />Also create starter Issues, Milestones, Labels, and organize Issues into Projects |
| 10/09 | Storage Rules          | Write configurations for Firebase and Amplify that enforce folder level read / write access control<br />Configurations should be efficient, yet portable so they can easily be added to projects |
| 10/09 | Controller Interfaces  | Implement the same basic operations for the Firebase and Amplify controllers. These controllers provide a uniform interface the useCloudFS hook can use to talk to a generic cloud platform |
| 10/23 | Security Rule Testing  | Create automated tests to ensure our security configurations correctly enforce the expected read / write access behavior |
| 10/23 | useCloudFS Hook        | Implement the useCloudFS hook by using operations provided by a generic controller interface |
| 11/17 | Demos                  | Create a demo site showcasing our work as well as make a plug and play file explorer component that can be used as an out of the box Storage UI component |
| 12/01 | Publishing             | Package the project as an NPM module, automate NPM releases, automate demo hosting, and write thorough documentation and usage guides |



## Team Management

We will be using GitHub extensively for our project management

| Github Feature | Purpose                                                      |
| -------------- | ------------------------------------------------------------ |
| Actions        | Automate testing and enforce code conventions on all pushes  |
| Issues         | Issues represent atomic units of work that need to be done. They are atomic in the sense that they will be hard for multiple people to work on the same issue at the same time and in the sense that an issue as a whole offers a discrete increase in functionality whereas a partially completed issue does not offer much at all |
| Labels         | All issues are labeled to give a sense of what technologies the issue deals with. This will help members find Issues based on what they are familiar with or what they want to learn |
| Milestones     | While atomic, there is fact a relative order some issues should be completed in. Milestones helps us track which Issues are interdependent, as well as give an overall deadline for these Issue groups |
| Projects       | Projects gives us a similar view as Milestones, but in a more detailed grid view where we can see the precise status (completed, reviewed, etc.) of each issue |