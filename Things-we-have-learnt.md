1. Opening the devise gem in atom:
- set your $EDITOR envrionment variable to atom (or which ever one you chose) by `export EDITOR=$(which atom)`
- then run `bundle open devise` 

2. To rollback migrations type:
- rake db:rollback
- rails destroy migration filename  e.g rails destroy migration AddUserToLike (this destroys the actual migration file)