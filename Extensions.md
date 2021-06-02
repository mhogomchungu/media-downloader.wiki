
This page contains a list of media downloader extensions and how to install them.
## How to install extensions.

1. Download a plugin from below list.
2. Start media downloader.
3. Go to "Configure" tab.
4. Click "Add a Plugin" button.
5. Select the downloaded json file in step 1 to install it.

## Plugins list.

### 1. Safari books.

Home Page: https://github.com/mhogomchungu/safaribooks

Download Url: https://github.com/mhogomchungu/media-downloader/releases/download/1.2.0/safaribooks.json

User name and password are required before downloading any media and you can add them in the json
file(look for "username" and "password" entries) or in the application's option field and the password format is "USERNAME:PASSWORD".

On Windows, the executable is self contained and does not have external dependencies.

On other platforms, make sure python3 is installed together with the following python3 packages: lxml>=4.1.1 and requests>=2.20.0

Make sure you have working internet connection when installing this plugin because Media Downloader will automatically download its executable.

### 2. yt-dlp.

Home Page: https://github.com/yt-dlp/yt-dlp

Download Url: https://github.com/mhogomchungu/media-downloader/releases/download/1.2.0/yt-dlp.json

Make sure you have working internet connection when installing this plugin because Media Downloader will automatically download its executable.

### 3. gallery-dl.

Home Page: https://github.com/mikf/gallery-dl

Download Url: https://github.com/mhogomchungu/media-downloader/releases/download/1.4.0/gallery-dl.json

Make sure you have working internet connection when installing this plugin because Media Downloader will automatically download its executable.

gallery-dl may ask for a username+password or a cookie file and steps to provide them are below:-

1. Click "Configure" tab.
2. Click "Engine's Default Options" tab.
3. Select "gallery-dl" as engine name.
4. If you want to use a cookie file then click the button to the right of the cookie file text field to bring up file chooser and choose a cookie file to be used.
5. If you want to use a username+password combo,enter them in the "Default Download Options" text field and the format is "-u $USERNAME -p $PASSWORD" where $USERNAME is your username and $PASSWORD is your password.

### 4. wget.

Home Page: https://www.gnu.org/software/wget/

Download Url: https://github.com/mhogomchungu/media-downloader/releases/download/1.2.0/wget.json

Media Downloader will NOT download this plugin's executable.