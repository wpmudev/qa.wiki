Start by reading [Installing plugins](https://premium.wpmudev.org/manuals/wpmu-manual-2/installing-regular-plugins-on-wpmu/) section in our comprehensive [WordPress and WordPress Multisite Manual](https://premium.wpmudev.org/wpmu-manual/) if you are new to WordPress.

### To install:

1. Download the plugin file
1. Unzip the file into a folder on your hard drive
1. Upload the **qa** folder to the **/wp-content/plugins/** folder on your site

* On regular WordPress installs - visit **Plugins** and Activate the plugin.
* For WordPress Multisite installs - Activate it blog-by-blog (say if you wanted to make it a Supporter premium plugin), or visit **Network Admin -> Plugins** and Network Activate the plugin

4. Login to your admin panel for WordPress or Multisite and activate the plugin:

### To use:

1. Go to **Settings -> Permalinks** in the site admin dashboard to check your permalink structure. Q&A uses pretty URLs so rewrites and pretty permalinks must be enabled.  Your permalinks can be anything but the default permalinks. ![Checking your permalinks](https://premium.wpmudev.org/wp-content/uploads/2011/04/faq70.jpg)
1. Go to **Questions -> Settings** in the site admin dashboard to assign capabilities to the roles of your choosing. ![Questions > Settings](https://premium.wpmudev.org/wp-content/uploads/2011/04/faq69.jpg)
1. Visit http://yoursite.com/questions/ask/ to create your first question. ![Asking a question with the FAQ plugin](https://premium.wpmudev.org/wp-content/uploads/2011/04/qa61.jpg)
1. Now all you need to do is use Custom menus with your theme or add a link on your site to direct your users to http://yoursite.com/questions/ask/

**Please note:**

*   Newly registered users are automatically logged in.
*   To prevent spam bots from running amok, we strongly recommend installing this free plugin:  [http://wordpress.org/extend/plugins/stop-spammer-registrations-plugin/](http://wordpress.org/extend/plugins/stop-spammer-registrations-plugin/)

#### Reputation points

Reputation points are set at the following values by default: Having an answer accepted: 15 Accepting an answer: 2 Having an Answer voted up: 10 Having a Question voted up: 5

##### Penalties:

Having a Question voted down: -2 Voting a Question or Answer down: -1

##### Customizing reputation points

Reputation point values can be changed by editing qa.php, which lists the values as follows: // Reputation multipliers define( 'QA_ANSWER_ACCEPTED', 15 ); define( 'QA_ANSWER_ACCEPTING', 2 ); define( 'QA_ANSWER_UP_VOTE', 10 ); define( 'QA_QUESTION_UP_VOTE', 5 ); define( 'QA_DOWN_VOTE', -2 ); define( 'QA_DOWN_VOTE_PENALTY', -1 );

#### Customization options

Optionally, you can further customize the appearance of the Q&A section, to better integrate it with your theme. To do so, simply copy the php files from default-templates into your theme folder and start customizing. If you want to disable the default plugin CSS, add the following line to your theme's functions.php file:

add_theme_support( 'qa_style' );

If you also want to disable the default JavaScript (not recommended), add the following line to your theme's functions.php file:

add_theme_support( 'qa_script' );

##### Customize your Root Slug

If you want to change the Slug, or url, of your Questions you can define any of the following in your wp-config.php QA_SLUG_ROOT QA_SLUG_ASK QA_SLUG_EDIT QA_SLUG_UNANSWERED QA_SLUG_TAGS QA_SLUG_CATEGORIES QA_SLUG_USER using the following format define('QA_SLUG_ROOT', 'yourslughere');