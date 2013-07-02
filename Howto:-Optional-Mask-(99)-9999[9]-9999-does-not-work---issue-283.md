# Mask (99) 9999[9]-9999 does not work - see issue 283

When you define a mask with an optional character like the mask (99) 9999[9]-9999, the mask gets translated to

1. * (99) 99999-9999
1. * (99) 9999-9999

As you can see, the input for the second mask is completely valid for the first mask.

So if you want to enter data for mask 2 and start typing 1212341234 you get (12) 12341-234_.

To solve this you have to make clear your intention; that you want to enter mask 2.

You need to type 121234-1234 (or 121234<space>1234) which will result in (12) 1234-1234