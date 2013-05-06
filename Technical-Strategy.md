[Home](https://github.com/srz2/CSC470/wiki) //
[Project Documents](https://github.com/srz2/CSC470/wiki/Project-Documents) //
[Developers](https://github.com/srz2/CSC470/wiki/Developers) //
[Technical Strategy](https://github.com/srz2/CSC470/wiki/Technical-Strategy) //
[Guides](https://github.com/srz2/CSC470/wiki/Guides) //
[Meeting Notes](https://github.com/srz2/CSC470/wiki/Meeting-Notes) //
[Feature Log] (https://github.com/srz2/CSC470/wiki/Feature-Log) // [Final Report](https://github.com/srz2/CSC470/wiki/Final-Project-Report)
* * *

###Project management

We will follow this exact [practice](http://nvie.com/posts/a-successful-git-branching-model/) in developing, fixing, and deploying our application. ([summary .pdf](https://github.com/srz2/CSC470/blob/master/Documentation/Git-branching-model.pdf))

(In retrospect, [this model](http://scottchacon.com/2011/08/31/github-flow.html) would have probably reduced enormous amounts of headache)

A [general suggestion](http://boxen.github.com/) for streamlining development on OSX is [Boxen](https://github.com/boxen/our-boxen). Boxen can eliminate a lot of headache. Seriously. It's magical.

### Issue tracker protocol

1. Every issue must be attached to a milestone
1. Every issue must be properly labeled
1. Every issue must follow the format "iPhone - issue name" or "Server - issue name"
1. Issue names must be concise
1. If further detail is needed, add a description
1. Issues will be [closed with commits](https://github.com/blog/1386-closing-issues-via-commit-messages)

### Versioning

We will follow [semantic versioning](http://semver.org/).

### [Resources](AWS-Resource-Management)

###Code styling

1. Minimize whitespace.
1. Keep things rigidly aligned.
1. Magic numbers should be defined descriptive constants.
1. Method names should be the most detailed descriptions sensible.
1. Methods & variables should begin in lowercase, classes uppercase. Both should use camelCase.
1. Methods and classes should use brackets on a new line, block brackets should remain on the same line.
1. Block brackets are required unless using a oneline statement.
1. Keep files organized in XCode: use the proper group folder for each file.
1. If it would not be completely apparent to someone looking at the code for the first time, comment it.
1. Comments should be placed previous if describing a block or method (/*), but placed on sameline if a note (//).
1. Samples:

		/* >>>>>>>>>>>>>>>>>>>>> listUserBuckets
		Prepares and presents a BucketList.
		>>>>>>>>>>>>>>>>>>>>>>>> */
		-(IBAction)listUserBuckets:(id)sender
		{
		    if (![AmazonClientManager hasCredentials]) {
		        [[Constants credentialsAlert] show];
		    }
		    else {
		        BucketList *bucketList = [[BucketList alloc] initWithStyle:UITableViewStylePlain];
		        [self.navigationController pushViewController:bucketList animated:YES];
		        [bucketList release];
		    }
		}

		/* >>>>>>>>>>>>>>>>>>>>> BucketList
		Contains and displays all buckets owned by a user.
		>>>>>>>>>>>>>>>>>>>>>>>> */
		@interface BucketList:UITableViewController
		{
		    NSMutableArray       *buckets;
		}

1. All files should use the following boilerplate.

		/*
		 * MyM: Map Your Moments "A Digital Travelogue"
		 *
		 * Developed using iOS and AWS for CSC Special Topics: Cloud Computing, Spring 2013 by
		 * Adam Cumiskey, Dave Hand, Tim Honeywell, Marcelo Mazzotti, Justin Wagner, and Steven Zilberberg
		 *
		 * $FILENAME
		 * File summary.
		 *
		 */