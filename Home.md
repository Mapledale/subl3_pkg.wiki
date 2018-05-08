Welcome to the subl3_pkg wiki!

In order to sync up Sublime Text 3 settings on different computers, do this at the first device:

`$ cd .config/sublime-text-3/Packages/User/`

`$ git init`

`$ git remote add origin <repository url>`

`$ git fetch`

`$ git commit -am "added: settings and packages"`

`$ git push`

At all the other devices, do this:

`$ cd .config/sublime-text-3/Packages/User/`

`$ mv Package\ Control.sublime-settings Package\ Control.sublime-settings-ori`

`$ rm Package\ Control.sublime-settings-ori`

`$ git init`

`$ git config --global user.email "ddengca@gmail.com"`

`$ git remote add origin https://github.com/Mapledale/subl3_pkg.git`

`$ git fetch origin master`

`$ git checkout -b master origin/master`

`$ git reset --hard origin/master`

`$ git add Preferences.sublime-settings `

`$ git commit -m 'sync up for Preferences.sublime-settings'`
