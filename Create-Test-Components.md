These commands are examples used in the [Address Book Tests repository](https://github.com/titusfortner/address_book_tests) to test the [Address Book App](https://github.com/titusfortner/address_book), which is deployed at https://address-book-example.herokuapp.com

The Result links below are based on Watir Install version *0.3.1*

### User Tests

```
watir generate test User signup login logout
```
[See Results](https://github.com/titusfortner/address_book_tests/commit/192512)

### User Data

```
watir generate data User email_address password
```
[See Results](https://github.com/titusfortner/address_book_tests/commit/70d8d0)

### Home Page

```
watir generate page Home current_user logout --url /
```
[See Results](https://github.com/titusfortner/address_book_tests/commit/6aebd9)

### SignUp and SignIn Pages

```
watir generate page SignUp:User email_address password --form true --url /sign_up
watir generate page SignIn:User email_address password --form true --url /sign_in
```
[See Results](https://github.com/titusfortner/address_book_tests/commit/9c06e6)

### Address Scaffolding

```
watir generate scaffold Address first_name last_name street_address secondary_address city state zip_code --url /addresses
```
[See Results](https://github.com/titusfortner/address_book_tests/commit/63c0db)
