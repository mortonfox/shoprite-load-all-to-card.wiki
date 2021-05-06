# Notes on building a Firefox extension

Install web-ext:

```sh
npm install -g web-ext
```

Use web-ext to pack the extension:

```sh
web-ext build
```

The packed extension will be a zip file under ``web-ext-artifacts/``

Sign the extension and convert it to an XPI file:

* Log in at <https://addons.mozilla.org/en-US/firefox/>.
* Under the username dropdown, select "Submit a New Add-on".
* Under "How to Distribute this Version", select "On your own".
* Click on "Continue".
* Click on "Select a file..." and upload the packed extension.
* Click on "Sign Add-on".
* Click on "No" and "Continue".
* Click on "Go to My Submissions".
* Click on "Created" to sort by created date.
* Click on the extension name.
* Click on "View All".
* Click on the version number.
* Click on the XPI file name to download it.
