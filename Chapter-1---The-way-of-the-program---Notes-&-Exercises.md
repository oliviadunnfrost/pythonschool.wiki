1.9  Exercises
-
**Exercise 1**  

It is a good idea to read this book in front of a computer so you can try out the examples as you go.

Whenever you are experimenting with a new feature, you should try to make mistakes. 

For example, in the “Hello, world!” program, 

**what happens if you leave out one of the quotation marks?**
```python
>>> ("Hello, World)
  File "<stdin>", line 1
    ("Hello, World)
                  ^
SyntaxError: EOL while scanning string literal
>>> 
```
Answer: Python recognises that there is an incomplete/incorrect request being made and throws an error and indicates where the error occured with the circumflex (^).

**What if you leave out both?** 
```
>>> (Hello, World)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Hello' is not defined
>>> 
```
Answer: Python treats 'Hello' as an Operator and as it is undefined it throws an error and indicates/calls attention to the error by using: 
```python
NameError: name 'Hello' is not defined
>>> 
```

**What if you spell print wrong?**
```python
>>> prnt("Hello,World")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'prnt' is not defined
>>> 
```
Answer: Python treats 'prnt' as an undefined function and clearly explains in the error print the issue. 

**This kind of experiment helps you remember what you read; it also helps when you are programming, because you get to know what the error messages mean. It is better to make mistakes now and on purpose than later and accidentally.**


***


**1. In a print statement, what happens if you leave out one of the parentheses -(-, or both -()-?**
**1** = 
```python
>>> print("Hello, World"
... 
... 
...)
Hello, World  
```
**NOTE: You can see the python interpretor keeps throwing three dots to prompt the user to close the print parentheses and will only complete the task when the close parentheses is included.**

**2** = 
```python
>>> print "Hello,World"
  File "<stdin>", line 1
    print "Hello,World"
                      ^
SyntaxError: Missing parentheses in call to 'print'. Did you mean print("Hello,World")?
>>> 
```
**Note: Python clearly points out the error and requests the user to clarify the request**


**2. If you are trying to print a string, what happens if you leave out one of the quotation marks,
or both?**

If you repeat the action of hitting enter it will continue to print three dots (...) on each subseqent line. 
>>>print"Hello, World" **OR** >>>print"Hello, World") Both result in a syntax error.  

**3. You can use a minus sign to make a negative number like -2. What happens if you put a plus sign before a number? What about 2++2?**
```python
>>> 2++2
4
>>> 
```
--------------------------------
```python
>>> +2++2
4
>>> 
```

Explanation: 
Python reads + (-,*,/...ect) as an operator(s) which can also be (a)
function(s), Python reads each operator/function individually initially left to right to establish the inputs and holds them temporarily in the _Call Stack_ 
(which is like a place for the computer to hold the inputs for processing). 
Example:
+++2 is assessed as +++2 
then it's placed into the Call stack as +++2 
then it is evaluated on the call stack from right to left.
 
It reads **2**, then **+**,  then **+**,  then **+**. as **+** does not effect the first imput (which is 2) the output is **2**. The **+** that appear before the 2 have no purpose in this example as they have no other number or operation or function to apply themselves to.

**4. In math notation, leading zeros are ok, as in 02. What happens if you try this in Python?**
```python
>>> 02+2
  File "<stdin>", line 1
    02+2
     ^
SyntaxError: invalid token
>>> 
```
Answer: Its a reserved for numerical base prefixes

**5. What happens if you have two values with no operator between them?**
Answer: It will throw an error without a operator or a function specified because it does not know what to do with the arbetrary numbers.
```python
>>> 25 24
  File "<stdin>", line 1
    25 24
        ^
SyntaxError: invalid syntax
>>> 
```


***


Exercise 1.2. Start the Python interpreter and use it as a calculator.


**1. How many seconds are there in 42 minutes 42 seconds?**
```python
>>> 42*60+42
2562
>>> 
```
Answer:2562

**2. How many miles are there in 10 kilometers? Hint: there are 1.61 kilometers in a mile.**
```python
>>> 10/1.61
6.211180124223602
>>> 
```
Answer:6.21118

**3.1 If you run a 10 kilometer race in 42 minutes 42 seconds, what is your average pace (time per mile in minutes and seconds)?** 
_10K = 6.2111_ run in _42 min 42 sec = 2562_
```python
>>> 2562/6.21118
412.48200824964016
>>> 
```
Answer: seconds per mile = 412.48200824964016
Convert: 412.48200824964016 into minutes and seconds.
```python
>>> 412.48200824964016/60
6.874700137494003
>>> 
```
But now I have to convert .8747% of 60seconds to find out how many seconds there are.
```python
>>> 0.8747001374940027*60
52.48200824964016
>>> 
```
Answer:52 seconds
So, the final answer is: 6 minutes and 52seconds Run per Mile over 6.2111 Miles Total. 
 
**3.2 What is your average speed in miles per hour?**
Divide the miles by the hours.
2562 sec = 42min 42sec 
2562 /60 = 42.7 (minutes)
```python
>>> 42.7/60
0.7116666666666667
>>> 
```
Answer:0.7116666666666667 Hours
6.2111 miles / 0.7116666666666667 Hours
```python
>>> 6.2111/0.711666
8.727549159296636
>>> 
```
What is your average speed in miles per hour?
Answer: 8.727549159296636 miles per hour

