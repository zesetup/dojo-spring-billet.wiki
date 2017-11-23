
http://dojo-dissolvable-barolo.eu-gb.mybluemix.net/


***


Git commands.

List branches:
git branch -a

Switch to another branch: 
git checkout DojoUI


-----
all changes are committed in both branches A and B:

git checkout A

git checkout --patch B f

The first command switches into branch A, into where I want to merge B's version of the file f. The second command patches the file f with f of HEAD of B.
