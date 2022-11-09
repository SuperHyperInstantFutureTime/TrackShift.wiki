Three categories of time tracking:

+ pub/chat - high level discussions, off topic tangents, probably involving beer.
+ planning/thinking - individual, on topic planning sessions.
+ business/development - progressing the business or developing code.


# 6/10/2022

3h pub @g105b @richardbirkin

Kick off meeting to plan how to break this project down to bring real value as a side project.


# 1/11/2022

3h pub @g105b @richardbirkin

Planning the first piece of concrete code to develop.

# 7/11/2022

3h development @g105b

1200: set up a new project and lay out the skeleton file structure for the first tests.
1215: class planning.

The first thing to do is figure out a general class structure for the most basic functionality. Because the app is going to support anonymous users, we should have the concept of a "User" in the system, but for now that'll just be a randomised ID. The plan for authentication will be to use [Authwave](http://github.com/Authwave), which will also just provide the app with a randomised ID, so the code won't need to be adapted for adding authentication.

The first thing a User of the system can do is upload one or more files, so these files need to be represented by a class. The type of file they upload can be anything, and it's the job of the app to understand the context of what's just been uploaded, so the `Upload` class needs to be abstract, extended by concrete classes such as `PRSStatementUpload` or `UnknownUpload`. This is the first thing that can be tested, so I'll make a start now and cover this functionality within an [`UploadManager` class](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/8c15b905be2e3d59f3b23f773736d87c5352a630/test/phpunit/UploadManagerTest.php#L5).

1225: [This is the first test, without any implementation](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/ece972d18e018d9eda0c46e26c949371cb6509b8/test/phpunit/UploadManagerTest.php#L7-L21). We upload a file with weird data that doesn't have any relevance to Trackshift, and we want to see it as an `UnknownUpload` rather than crashing.

1230: [This is the simplest possible way to satisfy the first test](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/4b82b3c47360964037598a46afd744286ddbd147/class/Upload/UploadManager.php#L5-L7). It just returns an UnknownUpload, no matter what. But the test passes, so next up I've got to flesh out the functionality so it _can_ detect a type of upload.

Oh, and by the way, Github Actions now runs the tests each time there's a commit: https://github.com/SuperHyperInstantFutureTime/Trackshift/actions/runs/3410359570 - Behat tests will come when there's web interactivity to play with.

1235: [The second test uses a known PRS CSV header format](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/f2badb005711397dfa454d7281b239114cf8203c/test/phpunit/UploadManagerTest.php#L23-L34) and require a little bit of _real_ implementation... but I've got to remember to not add any complexity, and only do the bare minimum to satisfy the test.

1245: [The PRS statement detection is simple](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/16332357bc3312ab59736f0a382882a31e31db82/class/Upload/UploadManager.php#L10) - it checks whether the file is a CSV, and if so, it checks for some known column headers.

Break: 20m

1320: I want to dive straight into adding value to the software, so I'm going to start writing some tests for the `PRSStatementUpload`, to drive the feature of creating a track amount aggregation.

Something I want to note here for another time is that I'm going to purposefully write some re-usable code directly into the PRS-specific implementation. It's probably accurate to say that all Upload types will have functions like `getTotalUsage()`, but until I get to the implementation of the other upload types, I don't want to think about it... so it's all going in the PRS class for now.

1330: After a bit of planning, I have some questions that I'm going to run by Biff:

1. Within a single statement, each track can be listed in different currencies. How should this be aggregated?
2. Within a single statement, one track can have different usages with a varied Share amount. Should this be taken into account when calculating? If so, does a usage line with 50% share and 0.01 Amount get calculated to 0.005 Amount, or is the 0.01 already taking into account the share?

I just had a chat with Biff and the answers to the above questions make everything really simple: The currency field is misleading - all values in "amount" are always in GBP. The currency just means which currency was used by PRS to invoice in. The Share field indicates what the Amount field is a share of - so the amount is always the amount made by the artist, after calculating the share, in the artist's local currency.

1340: [Test: Getting the usage total of a PRS statement](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/9d80cbc31eb7d93ced9d02e920b4b1511436dad5/test/phpunit/Upload/PRSStatementUploadTest.php#L7-L26).

Break: 30m

1420: The total is now getting extracted for PRS statements. To get the basics working, I implemented basic `Money` and `Usage` classes, which will need to be tested separately when we come to it, but PHPUnit remind me to do it be complaining about the classes not having 100% test coverage.

1425: The last bit of functionality I need to implement now is to aggregate the usages by their song title, [so here's the test for that](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/d8914973168c62f25af242e41420b31ab5714202/test/phpunit/Upload/PRSStatementUploadTest.php#L28-L50).

1450: The aggregations are now adding up nicely. The last bit of test driven functionality I'd like to do today is to iterate over the aggregations, then I'll drop this into an HTML table and hook up the upload of a real file. Let's see if I can do this before half past.

1515: [I've added an Iterator to the Aggregation class](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/ddeb5bacf15c006a5fa77579080cc92a74637eb1/test/phpunit/Usage/AggregationTest.php#L11-L55) that allows an Aggregation to list out all of its usages, collated by a single property (e.g. all usages for one track name). Next up: web interface.

1540: [The most basic and hacky web interface possible](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/121fca13e097cae84a186b57b1f217e776266611/page/index.php#L11), quick demo:

![Demo of first Trackshift prototype](https://user-images.githubusercontent.com/358014/200356086-f837608f-2a56-46b8-aa19-6fb45341ffce.gif)

The code that represents the logic of the system has been developed from the tests first, which massively helps keep things simple and fast to prototype. The index.php code linked above is really hacky for now, just to visualise something, and contains a bit of its own logic (like sorting by amount, for example), but in time I will refactor it to only call the functions within the classes that are already tested.

That's enough for today. Will catch up with Biff soon.

# 8/11/2022

1h @richardbirkin

1h5m planning @richardbirkin

A 30 min call with Grantify to assess eligibility for a UK Smart Grant. Signs point to Yes. However, I wasn't aware that Grantify was a commercial operation and their assist with applications is very costly. Will look into how complex the application process is and judge whether we can do it, and maybe get a freelancer for a day to proof read and improve.

Setup a follow up call with Grantify for later this week but feel like it will be me saying we don't wish to take it further with them at this time.

Spent 30 mins adding PRS Distribution Statement header row definitions. Greg had called me earlier in the week to ask about Amounts, Shares and Currencies. So I thought I'd put my answers in the wiki and do the rest of the cols while I was at it. Still a work in progress as there are many columns.

Quick 5 minute call with Greg to relay the results of the Grantify call.

# 9/11/2022

1h development @richardbirkin

Completed the definitions/clarification on all header row items for PRS Distribution Statements.

??? development @g105b

1800: I'm going to simplify the tests we have so far, so the CSV content is stored within files in the `test/files` directory. That way, we have a bunch of fake files to use, rather than the content being supplied directly in the unit tests and most importantly, these files can be uploaded into the web interface by the Behat tests.

Here's an example CSV file with the bare minimum for testing: https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/658e366cb6a13f94b659b42ef117a2e1f23c764e/test/files/prs-simple-3-songs.csv

And the updated unit tests pass: https://github.com/SuperHyperInstantFutureTime/Trackshift/actions/runs/3430639551

1810: The first Behat scripts need to be added to the repository, for testing anonymous usage in the browser...

Here is the first Behat test: https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/fb79fda92e4860090043df78dfad59f828c3cf26/test/behat/features/anonymous-user.feature - it can be run locally, but I need to look at how to get Behat running within our Github Actions test runs. I'll take a look at that next week.

For now, I need to actually add some value: I'm going to make it add multiple PRS statements. Here's a checklist:

+ [x] Add a "clear" button to the webpage, to wipe out anything you've already uploaded.
+ [x] Allow a new upload to combine with the existing uploads.
+ [x] Allow uploading multiple files at once.

`UploadManager`'s `load()` function can take more than one file path, and the result is a `Statement` object that contains zero or more `Upload` objects: https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/97899a7f254ab31cf31e79b491b8768dd22d5d5d/test/phpunit/Upload/UploadManagerTest.php#L30-L42

The new `Statement` object will have a `clear()` function that will delete all of the contained Uploads, which means the `UploadManager` or `Upload` needs a `delete()` function. [Implementing this test now](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/0a308c38661d913b5ae87383d606631e829c9b42/test/phpunit/Usage/StatementTest.php#L26-L36)...

1900: Functionality is complete, now to test it in a web browser.

[Here's the first new Behat test](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/3a4d2e1880921a076cc2705e99eba3ed74e5c274/test/behat/features/upload-prs.feature#L6-L12)

1905: [Here's the implementation](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/a212c92617ccb27463741e5349121e1a95a6d47c/page/index.php#L78-L89)

1910: [Here's the end-test for the latest feature](https://github.com/SuperHyperInstantFutureTime/Trackshift/blob/3699fd508400efda075e5f7d1867450806480e2f/test/behat/features/upload-prs.feature#L14-L27)

And a sign-off screen recording of it in action: 

![Peek 2022-11-09 19-15](https://user-images.githubusercontent.com/358014/200921193-ac22dd18-78ed-46fa-862b-935dab7415c4.gif)