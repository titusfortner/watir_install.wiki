# Open Terminal
For those who don't have a programming background: the terminal is the primary interface to use with the code are writing. 

* Hold down the Command key and press the spacebar to open Spotlight search
* Type Terminal and hit enter

# Install [HomeBrew](http://brew.sh)
HomeBrew provides an easy way to install things you need.
Copy and paste this into the terminal and hit enter:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# Install [rbenv](https://github.com/rbenv/rbenv#readme)
rbenv is the easiest way to manage your Ruby environment.
Copy and paste this into the terminal:
```
brew install rbenv
rbenv init
touch ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
```

Copy and paste this into the terminal:
```
rbenv install 2.3.4
rbenv local 2.3.4
```
