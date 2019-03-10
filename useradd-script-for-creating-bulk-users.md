#!/bin/bash
# this filename is useradd.sh

for username in $(<test)
do
 pass=$(perl -e 'print crypt($ARGV[0], "password")' $username)
 useradd -m -p $pass $username
 [ $? -eq 0 ] && echo "$username has been added to system!" || echo "Failed to add a user!"
done


