## Fri 8 March

Erin and David learnt to be very careful about noticing when you give a callback as an argument, that you really give a function reference and not an instruction to invoke the function immediately. Further, that a callback is something that only runs after a super-function completes.

## Thur 7 March
If you're having trouble starting the server, type:
`rm /usr/local/var/postgres/postmaster.pid`

https://stackoverflow.com/questions/13410686/postgres-could-not-connect-to-server

## Wed 6 March

1. How to stub current_user for a view spec:

    allow(view).to receive(:current_user).and_return(User.first)

## Wed 27 Feb

1. Opening the devise gem in atom:
- set your $EDITOR envrionment variable to atom (or which ever one you chose) by `export EDITOR=$(which atom)`
- then run `bundle open devise` 

2. To rollback migrations type:
- `rake db:rollback`
- rails destroy migration filename  e.g `rails destroy migration AddUserToLike` (this destroys the actual migration file)

3. If you're reviewing a pull request which doesn't add new tests (e.g. at project setup), make sure to download the code (migrate databases, etc.) and test it manually.