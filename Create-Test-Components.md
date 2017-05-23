### User Data

```
watir generate data User email_address password
```

### Home Page

```
watir generate page Home current_user logout --url http://localhost:3000
```

### SignUp and SignIn Pages

```
watir generate page SignUp:User email_address password --form true --url http://localhost:3000/sign_up
watir generate page SignIn:User email_address password --form true --url http://localhost:3000/sign_in
```

### User Tests

```
watir generate test User signup login logout
```

### Address Scaffolding

```
watir generate scaffold Address first_name last_name street_address secondary_address city state zip_code country birthday note --url http://localhost:3000/addresses
```
