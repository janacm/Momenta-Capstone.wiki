Tired of typing those long string in? No worries, android auto complete does it allllllll for you.

How does it work? Super easy.

First off, find the TextView you want to add AutoComplete too and simply replace it with AutoCompleteTextView. You can add the same android parameters under the TextView as well as android:completeionThreshold which sets at which number of characters the suggestions appear (so if I had it set to 1, after the first character is entered all teh associated suggestions would pop up).

Now you're done with that. Next is the java class in which the fragment is used. Create a AutoCompleteTextView object (and import the proper classes) or just follow this guide on google! That's what i did :) 

https://developer.android.com/reference/android/widget/AutoCompleteTextView.html

The java class will reference an array of strings. In this array is where you will have all the suggestions. I have added these values in the existing strings.xml file. It can be referenced in the java class but adding it in the strings.xml makes it a bit neater.