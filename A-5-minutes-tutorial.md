# 1. Download this GIT repository

Download this GIT Repository [HERE](https://github.com/xdxdVSxdxd/DatapoiesisPub/archive/master.zip)

Unzip it somewhere.

# 2. Delete files

Delete the files in the _sections_ folder.

Empty the _publication.json_ file in the _data_ folder.

# 3. Create Publication File

Edit the _publication.json_ file in the _data_ folder, and add this content:

```JSON
{
	"configuration": {
		"title": "A wonderful publication",
		"subtitle": "A wornderful publication must have a subtitle",
		"coverimage": "images/cover.jpg"
	},
	"sections": [

		{
			"title": "Introduction",
			"datafile": "sections/file1.txt"
		},

		{
			"title": "Chapters",
			"sections": [

				{
					"title": "Chapter 1",
					"datafile": "sections/file2.txt"
				},
				{
					"title": "Chapter 2",
					"datafile": "sections/file3.txt"
				}

			]
		}

	]
}
```

# 4. Create Content Files

Go to the _sections_ folder and create 3 files:

**file1.txt**
```
# Introduction
This is an introduction
```

**file2.txt**
```
# Chapter 1
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec commodo tellus nec eleifend dapibus. Cras nisi risus, feugiat eu scelerisque sit amet, luctus quis eros. Nulla eleifend neque in massa condimentum, at consequat eros maximus. Quisque iaculis enim urna, at tristique felis tempus quis. Aenean luctus tempus metus sed convallis. Integer at risus arcu. Fusce et risus dignissim eros interdum elementum. Suspendisse eleifend lacus et nisl fringilla, ut condimentum erat rhoncus. Nullam dignissim tortor quis finibus eleifend. Nam ac mi id leo consectetur tempus sit amet a nibh. Nam nisi nunc, volutpat eget vestibulum ut, molestie eu felis. Ut id tellus at quam blandit tristique. Suspendisse ut scelerisque nulla, in lobortis lorem. Integer sed magna sagittis, condimentum sapien eu, scelerisque ligula. Vivamus non ipsum sit amet diam commodo semper. Duis luctus nisi ut vehicula efficitur. 
```

**file3.txt**
```
# Chapter 2
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec commodo tellus nec eleifend dapibus. Cras nisi risus, feugiat eu scelerisque sit amet, luctus quis eros. Nulla eleifend neque in massa condimentum, at consequat eros maximus. Quisque iaculis enim urna, at tristique felis tempus quis. Aenean luctus tempus metus sed convallis. Integer at risus arcu. Fusce et risus dignissim eros interdum elementum. Suspendisse eleifend lacus et nisl fringilla, ut condimentum erat rhoncus. Nullam dignissim tortor quis finibus eleifend. Nam ac mi id leo consectetur tempus sit amet a nibh. Nam nisi nunc, volutpat eget vestibulum ut, molestie eu felis. Ut id tellus at quam blandit tristique. Suspendisse ut scelerisque nulla, in lobortis lorem. Integer sed magna sagittis, condimentum sapien eu, scelerisque ligula. Vivamus non ipsum sit amet diam commodo semper. Duis luctus nisi ut vehicula efficitur. 
```

# 5. Load a Webserver and Navigate

If you don't have it already, [download/install Node/NPM's test http server](https://www.npmjs.com/package/http-server), run it from the command line – using the command `http-server` – in the folder where _index.html_ is.

Navigate to [http://127.0.0.1:8080](http://127.0.0.1:8080)

**Et voilà!** :)