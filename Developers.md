----

**This is info that will be helpful for developers contributing to this project.**

----

1. [Wordpress](#wordpress)
1. [Timber](#timber)
1. [Bootstrap](#bootstrap)
1. [Pushing Changes](#pushing-changes)
1. [Amazon S3 Media](#amazon-s3-media)

----

### Wordpress
* The site is built on the most updated version of Wordpress multisite.
* The core of Wordpress and all plugins are fully updatable, however, they should not be updated on the production server. They should be updated locally, and tested on the staging server before being pushed to the live repository.
* The themes is built partly on the [Bones framework](http://themble.com/bones/)

--

### Timber
The site's controller/view model is entirely based on [Timber: Twig for Wordpress](http://upstatement.com/timber/). You can find [the docs here](https://github.com/jarednova/timber/wiki).

Basically, the standard wordpress templates act as controllers and the twig files are the views. For example, your PHP goes in single.php, that loads single.twig while passing in all the variables you need through the built in $context, and the twig files use for loops and if stamenets along with HTML to create your

--

### Bootstrap

CSS: All CSS is actually SASS that should be compiled locally. I use codekit, but you can use other apps or even the Ruby gem for the command line. The input file is`bootstrap/scss/bootstrap.scss`, but most of your custom scss will be under `library/custom_scss`.

JS: All the JS you'll need is at `bootstrap/js/bootstrap.js`

--

### Pushing Changes
The project is hosted as a private Beanstalk app repo, so check the project's Basecamp for instructions.

--

### Amazon S3 Media
Every piece of media that is uploaded to wordpress does not upload the asset to the Amazon EC2 server. It actually uploads it to an external Amazon S3 bucket so the app server doesn't have to handle all of those asset http requests. An example of a link to the bucket is: 
https://s3-us-west-1.amazonaws.com/baysideonline4.0/wp-content/uploads/2011/05/02212010.pdf