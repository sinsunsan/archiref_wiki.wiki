* Serving with apache 2 / https://github.com/mgechev/angular-seed/wiki/Deploying-prod-build-to-Apache-2

Beware error  500  in apache can be caused just by wrong permission 
 typically the group should be www-data. 
If removing the .htaccess do not remove the error 500, it should be that. 
Indeed apache cannot read the directory, despite it is being said to allowOverride which mean looking for a .htaccess file. 

