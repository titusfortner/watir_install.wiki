# Install git
Copy and paste this into the terminal:
```
sudo apt-get install git
```

# Install [ruby-install](https://github.com/postmodern/ruby-install#readme)
Copy and paste this into the terminal:
```
wget -O ruby-install-0.6.0.tar.gz https://github.com/postmodern/ruby-install/archive/v0.6.0.tar.gz
tar -xzvf ruby-install-0.6.0.tar.gz
cd ruby-install-0.6.0/
sudo make install
ruby-install ruby 2.2.6
```
  
# Install [chruby](https://github.com/postmodern/chruby#readme)
Copy and paste this into the terminal:
```
cd ../
wget -O chruby-0.3.9.tar.gz https://github.com/postmodern/chruby/archive/v0.3.9.tar.gz
tar -xzvf chruby-0.3.9.tar.gz
cd chruby-0.3.9/
sudo make install
sudo ./scripts/setup.sh
xed ~/.bash_profile
```

Copy and paste this into the bash_profile file that opened in TextEdit:
```
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh
```
Save file and Close TextEdit

Copy and paste this into the terminal and hit enter:
```
source ~/.bash_profile
chruby 2.3.3
```