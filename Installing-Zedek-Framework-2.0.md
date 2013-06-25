# Creating your first application follow these steps:

1. Download this repo so you have a folder named "zedek" or what ever else you want to call it in a non web accessible folder. This is one of the security features of Zedek2.0.
2. in your web accessible folder u will require 3 files and a folder being a ".htaccess" file, a router file named as you desire such as "router.php", a "favicon.ico" file and a folder for your public files.
3. The contents of the .htaccess file should redirect all traffic to the router file while excluding the public folder contents:

## .htaccess contents

`    RewriteEngine On
    RewriteCond %{REQUEST_URI} !/public/.*$ 
    RewriteCond %{REQUEST_URI} !/favicon\.ico$
    RewriteRule ^(.*)$ router.php
`
*Ensure you have mod_rewrite enabled and properly configured


## router.php contents 

`    <?php
      require_once "/path/to/zedek/anchor.php";
    ?>
 `   
and you are about done with the web parts.

on a windows machine it would look more like:
`
    <?php
        require_once "drive:\\path\\to\\anchor.php";
    ?>
`

## anchor.php 
Within the anchor file online 6 set the root constant to the path leading to the zedek app ending with a trailing slash
`
    const zroot="/path/to/zedek/";
`

Once done you should see your app on your website with a successful install message.

`require_once "/path/to/zedek/anchor.php"`