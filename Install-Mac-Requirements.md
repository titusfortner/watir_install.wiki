# Install [HomeBrew](http://brew.sh)
Hold down the Command key and press the spacebar to open Spotlight search
Type Terminal and hit enter

Copy and paste this into the terminal and hit enter:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# Install [rbenv](https://github.com/rbenv/rbenv#readme)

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
