### Create Workspace

```
mkdir ~/workspace
```

### Run Test App (Optional)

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

If you want to run on Heroku, use this command:

```
watir new address_book --base_url https://address-book-example.herokuapp.com/
```