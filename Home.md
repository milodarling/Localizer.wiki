## Welcome to the Localizer wiki!

Localizer helps easily translate .strings files, making it relatively painless for the user *and* the developer. When Localizer gets onto Cydia, developers can add it as a dependency and install their own .strings files (uniquely named! Otherwise it will cause problems) to `/Library/Localizer/FilesToLocalize`. Strings files can be regular old strings files; however, I *highly* recommend you add one more key/value pair to your strings, and that is `"LocalizerDevEmail" = "youremail@example.com"` which allows the user to just tap a button and email you to translated .strings file :).

###TODO (and you guys can help with this!) : 

* Allow a language selector that lists all of the iOS languages and saves it as the correct ISO code so the developer doesn't have to look up the region/language codes.

* Make it a PSEditableListController so the user can use the UI to delete .strings files when they're done.

* Maybe make the API better than just a .strings file? Right now it kind of depends on each dev naming their files uniquely or else there will be problems :/