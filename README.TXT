47. The balance changes when we insert money. Inserting 0 cents will not change anything. Having entered 0 cents
will give the following error message in the terminal window: Use a positive amount rather than: 0

48. Inserting 0 cents should no longer give an error message. After testing, it's exactly that, and it seems like
there are no other differences, especially since inserting 0 cents will not increase the balance. Only thing is
there is no warning saying that you need to insert a positive amount.

50. boolean always has two possible values, true or false. It was very much well suited as it was used to control
the visibility of the object, and visibility has exactly two states as well: visible and invisible.

51. In the naive-ticket-machine, you can print a ticket regardless of whether there is money in the balance or not.
In the better-ticket-machine, not only do you need to have money but you need the amount the machine requires you
to have in order to buy a ticket.

52. The code still compiles so yes, we can remove the else part. Attempting to print a ticket without inserting money just does nothing, no error message,
nor does it print a ticket.

53. The method will not subtract without having the required amount of money to buy a ticket. It will never go under 0.

55. saving = price * discount;

56. mean = total / count;

58. Using String Concatenation is easier as the code is more straight forward and I get to use "+ budget +", which is simpler than "%d cents %n".

59. This version does not give the same results as it sets balance to 0 before returning it. The other version returns  the balance before resetting.

60. It will not compile as balance = 0; becomes an unreachable statement. Code after a return statement is skipped.

61. This version does compile. However, after inspecting the object, I can see that the price is not correctly set (says it's 0 when it's supposed to
be 100). This is because it no longer assigns price to the class's price field.

64. New fields and methods need to be added as well as changes to printTicket() method.


NOTE: STEP 64 WAS NOT DONE ON A SEPERATE PROJECT BUT ON THIS ONE, apologies for the mistake.