Attendees: Tom, Jason, Jay, Bhavana and Anusha

* We discussed the three issues and the order in which we will be doing them
    * [#3 - Code to generate objects to use in Fedora 6 testing](https://github.com/tomwrobel/dps/issues/3)
    * [#2 - Fedora 6 behavioural testing requirements](https://github.com/tomwrobel/dps/issues/2)
    * [#1 - Fedora 6 performance testing requirements](https://github.com/tomwrobel/dps/issues/1)

* We will be writing code to generate objects and the test framework in python3

* To start with, we will use docker to install Fedora in our local dev environment. Once servers and access is in place, there is an [issue - #4](https://github.com/tomwrobel/dps/issues/1) to address how Fedora is going to be deployed.

* Tom will add what an ORA OCFL object looks like to this repo (invite sent to github.com/tomwrobel/ora_ocfl - a mirror of gitlab ora_ocfl)
    * Put and Post requests should not be needlessly transactional (every PUT or POST request should not create a new version).
    * A version directory is created only when needed (open transactions and do everything in that transaction, as a part of a version)
    * Test what happens when 
        * the same files are uploaded again
        * when files have the same name

       A new version should be created.
    * The base of the ORA OCFL object need not be deep as in the examples, and when doing pair trees, there is a preference to keep it shallow (no more than 2 or 3 pairs deep).

Update: The ORA OCFL repo is at https://github.com/tomwrobel/ora_ocfl
