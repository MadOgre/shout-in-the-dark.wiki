# Development notes!

The config.js file has been removed from the repo as it can contain sensitive database credentials.

For the local fork use the following file. File shout be placed in the root directory of the application.

---------------------------------------

```module.exports = {```
	```database: {```
		```url: {```
			```development: 'mongodb://localhost/shout',```
			```production: 'mongodb://localhost/shout'			```
		```},```
		```credentials: {```
			```production: {```
			  ```user: 'shout',```
			  ```pass: 'password',```
			  ```auth: {```
			    ```authdb: 'admin'```
				```}					```
			```},```
			```development: {}```
		```}```
	```},```
	```default_transparency_path: process.cwd() + '/public/img/common/transparency.png'```
```};```

--------------------------------------