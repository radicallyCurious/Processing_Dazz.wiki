# What is a Variable?

In math, a variable acts like a placeholder of sorts. If you have ever taken algebra, you would know that if I said "what is the value of x in the equation _x + 5 = 8_". That being said, _x_ would hold a value of 3.

In programming, variables are slightly different. Sure, you can still think of them as placeholders, but to truly understand variables, you must change your thinking just a little bit. If you haven't already done so, take a look at the page entitled "Computer Memory", and then come back to here.

Let's recap on memory real quick. Computers have memory, and that memory can be broken down into individual _cells_. Each _cell_ has a specific address, telling you where it is located. Well, variables, once created, are stored in one of these _cells_, and has an address.

Now let's talk about a variable. Rather than think of a variable as a placeholder, we can think of it as a container. So imagine a box. You can put things inside of your box, and keep them there for as long as you like. In addition to being able to hold something, a box lets you _store_ that thing; this means that if you put something in your box, go away for a few days, and come back, it will still be there. Same thing goes for a variable. You can store a certain value inside of a variable, which you can use later at any time.

Creating a variable is pretty simple to actually do, but understanding what you are doing is much harder. Here's how you create a variable:  
`int myFirstVariable;`

So what did we do here? We just **declared** a variable called "myFirstVariable;". It is a variable of the data type "int" which stands for _integer_. (If you have not taken a look at the "Computer Memory" wiki page, then I suggest you do so; it will help you to understand what a data type is.) So instead of putting _int_ in front our variable's name, we could put _float_ or _double_, or any other data type. The variable's name can not be separated by spaces and is "case sensitive". So, we could NOT declare our variable as  
`int my first variable`. But, this is okay: `int myfirstvariable;`. It's a little harder to read, though.  
What does "case sensitive" mean? Well, if we _declare_ two variables, like this: `int MyFirstVariable;`, `int myFirstVariable;`. These two variables are not the same; they are different.

We know how to **declare** a variable, but how do we give it a value? Here's how:  
`int myFirstVariable = 2;` So, we have a variable called "myFirstVariable" of the data type "int" and we _assgined_ it a value of 2. We just **defined** our variable. When we use an equal sign after the name of a variable, that is called assignment because we are assigning(also known as: giving) the variable a value.  
The value we assign a variable depends on it's data type. So here's a list to help us out:

|Data Type | Value To Be Assgined|
|:--------:|:-------------------:|
| Integer  |        2            |
|  Float   |       2.0           |
|  Double  |       2.0           |
|  String  |      "two"          |

Happy coding!