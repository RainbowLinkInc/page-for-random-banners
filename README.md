# page-for-random-banners
WordPress Plugin ( https://wordpress.org/plugins/page-for-random-banners )

=== Page for Random Banners ===

Contributors: rainbowlinkinc

Donate link: https://www.Rainbow-Link.com/catalogue.htm?&item_no=RLF15&link_id=gh

Tags: random banners

Requires at least: 4.4.2

Tested up to: 7.2

Stable tag: 1.3.9

Requires PHP: 8.0

License: GPLv2 or later

License URI: http://www.gnu.org/licenses/gpl-2.0.html

This plugin allows you to create a custom page where banner images are displayed in a different random order every time the page is loaded.

== Description ==

Page for Random Banners provides a way to display banner images randomly on a dedicated page. Every time the page is accessed, the order of the banners is shuffled automatically.

📺 Video: How to Use  
https://youtu.be/rxGcSPCgyfs

📺 SlideShow: How to Use  
https://www.Rainbow-Link.com/catalogue.htm?&item_no=RLF15#make_index3

📁 Live Demo:  
https://www.secure-formmail.net/?p=46

📁 Sample banners are included in:  
`/wp-content/plugins/page-for-random-banners/example/images`

【How to Install】
(0) Log into your WordPress admin panel and install this plugin, along with the required plugin “Custom Post Template”.  

(1) Go to: Page for Random Banners > Add a New Page for Random Banners.
(2) Using the TinyMCE editor in “Text” mode, write your banner layout using one of the following formats:

Format 1 (linked image): `<a href=""><img src=""></a>`  
Format 2 (image only): `<img src="">`

⚠️ For optimal randomness, we recommend using only one format per page.

(3) Under “Post Template”, choose “Page for Random Banners [Header Footer]”.
(4) Click “Publish” to save your page.
(5) Optionally, create and apply a custom stylesheet by modifying `header.php`.  
   Sample CSS is available in:  
   `/wp-content/plugins/page-for-random-banners/example`


【FAQ】 
https://www.Rainbow-Link.com/catalogue.htm?&item_no=RLF15#faq


【Inquiry】
For support or inquiries, please contact the plugin author directly:  
https://www.Rainbow-Link.com/catalogue.htm?&item_no=RLF15#inquiry


【Latest Update】
= 1.3.9 =
Dec 11, 2026: Added a new template, `single-pfrb_OnePage.php`, to the `templates` folder. It works like the existing `single-pfrb_HeaderFooter.php` template and includes built-in styles that display banners side by side. Simply copy the template into your theme folder to start using it. (translated by ChatGPT-6.2 Sol)

= 1.3.8 =
Jan 2, 2026: Renewed the HowTo-Video and assets. Incorporated the parts had published as components on Github into the templates.
- New Plugin-Logo Created by ChatGPT-5.2 
