## How to add a new site

### 1. Choose a site

I use `marple` for detection of sites that aren't supported by socid_extractor:

```sh
./marple.py soxoj -v --plugin socid_extractor
```

<img src="https://i.imgur.com/Fbv7bSk.png" height="400"/>

If you don't see extracted info after the URL, then the site is not supported by socid_extractor yet.

### 2. Check the page source code for extra data

Usually, there is a lot of data about a user in the HTML code of a profile page.
Let's check: open a source code with a browser or make `curl URL > page.html` and do Ctrl+F of username with your text editor. 

### 3. Choose way to extract information
