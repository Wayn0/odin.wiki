OpenBSD httpd does not have apache's mod_rewrite but it has all the rewrite functionality required to make this little framework work just fine.

Example server configuration:



    server "www.example.com" {
		listen on * tls port 443
		root "/htdocs/www.example.com"
		tls {
			certificate "/etc/ssl/www.example.com.fullchain.pem"
			key "/etc/ssl/private/www.example.com.key"
		}
		location "/.well-known/acme-challenge/*" {
	    	root "/acme"
	    	request strip 2
	  	}
		#index.php is the entry point of the application and runs the php fastcgi.
		location match "index.php" {
			root { "/vhosts/www.example.com" }
			fastcgi socket "/run/php-fpm.sock"
		}
		#all others locations rewrite to /index.php
			location match "(.*)" {
			request rewrite "/index.php?url=$REQUEST_URI"
		}
	}