When working on the project, you should keep to the following workflow to prevent data loss, most if not all of this is done in GitHub Desktop:

# Updating
1. Unpack your changes either using `npm run unpack` or the .bat file included in the module folder
2. Commit or stash any changes you might have
3. Push your changes if you've made any commits
4. Pull any new changes in
5. Pack any changes that have been pulled in back into foundry by using `npm run pack` or the .bat file

# Making changes
1. Make sure you're up-to-date by following the update steps above
2. Make your changes inside of Foundry
3. **UNPACK** your changes, packing at this point will overwrite everything you've done!
4. Commit your changes
5. Push your changes to GitHub