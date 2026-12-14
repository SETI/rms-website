## Local deployment:

You will need 3 shell windows/tabs running 3 processes:

1. run a small local web server with python SimpleHTTPServer
- run the jekyll watch command
- rsync the site built by jekyll (2) into the directory served by python (1)

### Details:

1. Navigate to the directory where you have a copy of the current website  which includes all its image assets and start the SimpleHTTTPServer on port 8000. For example I keep this in ~/sites/ringsnode:

        cd ~/sites/ringsnode/
        python -m SimpleHTTPServer 8000

	Then load this in a browser:

    	http://127.0.0.1:8000


2. Tell Jekyll to start watching local changes. First open and edit the _config.yml for what directory you want to work on. Then in the jekyll website directory issue the jekyll build --watch command:

        cd ~/projects/ringsnode_website/website/
        jekyll build --watch


3. In another tab, in the same directory as step 2, start rsyncing that jekyll build directory to the local deployment directory served by SimpleHTTPServer (see __Note__ below)

	__On a Mac__:

        while :; do clear; rsync -a -v _site/ /Users/lballard/sites/ringsnode; sleep 2; done

	In __Linux__ you have the watch command:

		watch -n 2 rsync -a -v _site/ /Users/lballard/sites/ringsnode

	In __Windows__ try something like this: write a small batch file, call it rsyncer.bat

		@ECHO OFF
		:loop
		  rsync -a -v _site/ /Users/lballard/sites/ringsnode;
		  timeout /t 2
		goto loop

	then run it like so:

		rsyncer

__Note:__ Before doing step 3 putting that rsync on repeat, make sure you've done the full rsync at least once:

	rsync -a -v _site/ /Users/lballard/sites/ringsnode


To run a simple DEBUG envinroment on windows:
You will need 2 shell windows:
1) cd website
   jekyll build --watch --config _config.yml,_config.local.yml

2) cd website\_site
   python -m http.server 4000   <or whatever socket you prefer>

__About _config.local.yml:__ This file holds your personal, local-only settings so you
don't have to edit `_config.yml` while testing. Jekyll reads the files listed in `--config`
from left to right, and any setting in a later file overrides the same setting in an
earlier one, so values in `_config.local.yml` win over `_config.yml`.

The file is listed in `.gitignore` and is never committed. Create it yourself in the
`website` directory before running the build command above (the build will fail if a
file named in `--config` doesn't exist). For example:

    # website/_config.local.yml - local testing only, not committed
    baseurl: ""
    assets_url: "/assets/static/"               # serve assets from a local copy
    press_releases_url: "/press_releases/"      # serve press releases from a local copy

    # Optional: build only the section you're working on (see the exclude
    # examples in _config.yml). A second "exclude:" line replaces the first,
    # so keep everything on one line.
    # exclude: [rpx, roses, ringocc, ...]

The local folders used above (`website/assets/static/` and `website/press_releases/`) are
also in `.gitignore`.
