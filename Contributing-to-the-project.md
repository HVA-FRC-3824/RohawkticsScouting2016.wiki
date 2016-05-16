[Home](Home)
#Contributing to the project#

First thing is to make sure you have a solid understanding git and the git workflow that will be used with this project. Explanation are linked down below. If new to android programing then there is a developer site that explains and demonstrates how to do many things when creating an android app [here](http://developer.android.com/guide/index.html).

## What is git? ##

Git is a distributed version control system. Git uses a concept of repositories, branches, and commits to keep track of the history of a collection of files. 

For more information about git look at the following:

* http://juristr.com/blog/2013/04/git-explained/

* http://git-scm.com/book/en/v2/Getting-Started-Git-Basics

## Our git workflow ##

At this time, we are planning to use a branch/pull request workflow. There is a nice guide to the flow [here](https://guides.github.com/introduction/flow/).

When implementing a new feature, you should create a branch off of master. Once you have implemented the new feature, you should create a pull request. At this point, the code will enter an informal review process prior to merging into master.

## Issue Tracking/Task board ##

We will be using Github's issue tracking to keep track of bugs, improvements, and tasks that need to worked on. Any time you find a bug it needs to be added with an adequate description to the list, so that we can make sure to fix it. New improvement ideas should also be added, so we can remember them.

##Dependencies##
Currently this project has three dependencies: Volley, Drag and Drop Listview, and MPAndroidChart.

*All should work as submodule, so won't need to be cloned individually. If ever updated testing will need to be done to make sure all uses still work.

###[Volley](https://android.googlesource.com/platform/frameworks/volley)###
Volley is an HTTP library that makes networking for Android apps easier and most importantly, faster. Specifically it is used to pull information from [The Blue Alliance](http://www.thebluealliance.com/) using their [API](http://www.thebluealliance.com/apidocs) such as match schedules and team lists. Guides on using it can be found [here](http://developer.android.com/training/volley/index.html).

*Pulling of information from The Blue Alliance is to be done before the regional/worlds as the devices will need wifi to do it and that may not (read probably will not) be available at an event.

###[Drag and Drop Listview](https://github.com/JayH5/drag-sort-listview)###
This is currently used in the pick list activity and it allows the creation of a list view that can drag and drop the list items.

###[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)###
This a charts library which allows the simple creation 8 different types of charts. 

A fourth dependency is used in the couchbase_test branch:
###[Couchbase](https://github.com/couchbase/couchbase-lite-android)###
This is a database library that implements couchDB