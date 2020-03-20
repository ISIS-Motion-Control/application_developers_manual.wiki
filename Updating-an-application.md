> [Wiki](Home) >[Updating an application](Updating-an-application)

Updating an application to the latest base code can be done by:

1. Update the applications `vendor_branch`
```
git checkout vendor_branch
git pull vendor
```
1. Merge the vendor branch into master
```
git checkout master
git merge vendor_branch
```

Depending on the changes made to the application you might have to resolve merge conflicts.