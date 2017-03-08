I've added some quotes along with the person who is recognized for them inside the strings.xml file. 

Make sure that if you do add a quote, to add the appropriate index number in front of the quote. The reason for this is because this index number is used to figure out who the quote belongs too.

ex) If you have a quote such as "this is an example quote" and your existing quote array looked like this:

.item> 1this is this first quote ./item>

.item> 2this is this second quote ./item>

.item> 3this is this third quote ./item>

The new quote should be inserted as:

.item> 4this is an example quote ./item>

and add the persons name at the bottom of the quoteCredit array.
