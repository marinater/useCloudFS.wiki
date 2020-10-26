* CREATE FOLDER
    * Unauthenticated user
    * Authenticated user with all valid data
    * Authenticated user with all valid data but folder already exists
    * Authenticated user with invalid data
        * make sure to try invalid data individually on every field
* DELETE FOLDER
    * Unauthenticated user
    * Authenticated user but folder does not exist
    * Authenticated user who is not folder's owner
    * Authenticated user that is folder's owner
* CHANGE PERMISSIONS
    * Unauthenticated user
    * Authenticated user but folder does not exist
    * Authenticated user who is not folder's owner
    * New folder owner is not given read / write access to folder
* DELETE FILE
    * Unauthenticated user
    * Unauthorized user
    * Authorized user
* UPLOAD FILE
    * Unauthenticated user
    * Unauthorized user
    * Authorized user
* DOWNLOAD FILE
    * Unauthenticated user
    * Unauthorized user
    * Authorized user
