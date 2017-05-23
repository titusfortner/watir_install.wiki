### Create Workspace

```
mkdir ~/workspace
```

### Run Test App

```
cd ~/workspace
git clone git@github.com:titusfortner/address_book.git address_book_app
cd address_book_app
gem install rails
rails db:migrate
rails server
```

### Test Project

```
cd ~/workspace
gem install watir_install
watir new address_book
cd address_book
```