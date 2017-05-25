### Create Workspace

```
mkdir ~/workspace
```

### Run Test App (Optional)

```
cd ~/workspace
rbenv local 2.3.4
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
watir new address_book --base_url http://localhost.com:3000
cd address_book
```

If you want to run on Heroku instead of locally, use this command:

```
watir new address_book --base_url https://address-book-example.herokuapp.com/
```