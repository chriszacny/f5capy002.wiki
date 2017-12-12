## Class Overview

![Python Learning Roadmap](https://github.com/chriszacny/ecapy102/blob/master/wiki_resources/images/pymap.png)

## Introductions

* Lightning intros

## F5 Code Academy

* Contribute / Teach!

## The Python REPL / Interpreter and Basic Screen Printing

* Python / Class Overview
    * Python is a dynamic, interpreted object oriented programming language aimed at helping you get stuff done, in addition to being an excellent systems integration language. 
    * First two sessions: Core Python
    * Second two sessions: Useful Python Modules

* https://docs.python.org/2/tutorial/interpreter.html
### Practice: 
* Go to command line
* Put the following code in simple_webserver.py:

        import SimpleHTTPServer
        import SocketServer

        PORT=8000
        handler = SimpleHTTPServer.SimpleHTTPRequestHandler
        httpd = SocketServer.TCPServer(("", PORT), handler)
        httpd.serve_forever()

* run: `python simple_webserver.py`

* An even easier way:

        python -m SimpleHTTPServer 8000

* Python implementations: CPython is the standard

* Python interpreter

### Practice:

        >>>'Testing 123'
        >>>import SimpleHTTPServer
        >>>1+1
        >>>exit()

## Variables and Primitive Data Types

* https://docs.python.org/3/library/stdtypes.html#built-in-types
* Python is dynamic and strongly typed

Strong typing: this will not work:

        a = 1 + 'x'

Dynamic typing:

        a = 1
        print(a)
        a = 'qwerty'

* Types:
    * Booleans
        * True / False
        * All Python objects can be tested for truth values. 
        * How object values evaluate to False:
            * constants defined to be false: None and False.
            * zero of any numeric type: 0, 0.0, 0j, Decimal(0), Fraction(0, 1)
            * empty sequences and collections: '', (), [], {}, set(), range(0)
    * Numerics
        * int(), float(), complex()
        * sys.float_info
        * Standard bit twiddling operations, e.g. 

                >>> a = 2
                >>> a<<1
                4
                >>> a<<2
                8

    * Sequences
        * Text sequences are strings: str()
        * Lists, tuples
    * Hashables
        * Dictionaries
        * Sets
    * bytes, bytearrays
* type()
* Arithmetic operators ( +, -, *, /, **, % )

### Practice:

        $ python        ## Run the Python interpreter
        >>> a = 6       
        >>> a           
        >>> a + 2
        >>> a = 'hi'    
        >>> a
        >>> len(a)      
        >>> a + len(a)  
        >>> a + str(len(a))  
        >>> foo         
        >>> ^D          ## type CTRL-d to exit (CTRL-z in Windows/DOS terminal)

## Basics of Functions
* Creating a Function in Python

        def my_function():        
            print('Hello world!')

* Function arguments (basic explanation)

        def my_function(an_integer):
            print(an_integer)

* Exiting a function

        def my_function(an_integer):
            i = 0
            if i < an_integer:
                return 'Less'
            else:
                return 'Greater than or equal'

* No return statement defaults to `return None`

* Functions are [first class objects](http://stackoverflow.com/questions/245192/what-are-first-class-objects) and can be assigned to variables and such:

        def my_function(an_integer):
            print(an_integer)

        function_pointer = my_function
        function_pointer(1234)

    * This allows for implementation of the [Strategy Design Pattern](https://en.wikipedia.org/wiki/Strategy_pattern) without the use of OOP classes. 
    * It is also required for using things like the sorted() function.
    * Built-in functions:
        * Always favor builtins. For example, don't try to come up with your own len() function to calculate the size of a string; the reason is, the builtins execute directly via C code, so they are very fast. If you build your own, unless you build your own C-extension, it will be nowhere near as fast.
        * Useful builtins: print(), str(), len(), open(), range()

### Practice:
Create a function that takes one integer argument and returns its value, multiplied by 2

## Conditionals and Scope
* if statement syntax

        >>> x = int(raw_input("Please enter an integer: "))
        Please enter an integer: 42
        >>> if x < 0:
        ...     x = 0
        ...     print 'Negative changed to zero'
        ... elif x == 0:
        ...     print 'Zero'
        ... elif x == 1:
        ...     print 'Single'
        ... else:
        ...     print 'More'
        ...
        More 

* Equality in Python
    * 'is' vs '=='
        * "You use == when comparing values and is when comparing identities."
            * Paraphrased from [http://stackoverflow.com/questions/2988017/string-comparison-in-python-is-vs](http://stackoverflow.com/questions/2988017/string-comparison-in-python-is-vs)
    * Boolean comparison
    * 'None'
    * 'id()' function
        * Memory address of the object

                >>> test1 = 1
                >>> test2 = test1
                >>> test3 = test2
                >>> id(test1)
                140377302549352
                >>> id(test2)
                140377302549352
                >>> id(test3)
                140377302549352

### Python indenting and scope

* Indentation to denote scope (4 spaces per level)
* Will the print statement below work? Try it!

        >>> if 1 == 1:
        ...     asdf = 1234
        ... 
        >>> print(asdf)

* LEGB Rule - paraphrased from: [http://stackoverflow.com/questions/291978/short-description-of-python-scoping-rules](http://stackoverflow.com/questions/291978/short-description-of-python-scoping-rules).
    * L, Local — Names assigned in any way within a function (def or lambda)), and not declared global in that function.
    * E, Enclosing function locals — Name in the local scope of any and all enclosing functions (def or lambda), from inner to outer.
    * G, Global (module) — Names assigned at the top-level of a module file, or declared global in a def within the file.
    * B, Built-in (Python) — Names preassigned in the built-in names module : open,range,SyntaxError,...


## Python Source Code, Packages and Modules
### Definitions
* Package: A directory of Python modules.
* Module: A Python source file.

### Laying out a Python project

        MyFilePackage (this is a package)
            \__init__.py (this is a module)
            \my_file_opener.py (this is a module)
            \my_database_manipulator.py (this is a module)
            \test
                \test_my_file_opener.py (this is a module)
                \test_my_database_manipulator.py (this is a module)

* Imports
* if \_\_name\_\_ == '\_\_main\_\_'
* Comments in code: # and """ """
### Practice / Homework:
    * On your computer, create a Python package that has the following structure:

            FibonacciCalculator
                \__init__.py
                \fibonacci_calculator.py

    * Implement fibonacci_calculator.py:

            def calculate(n):
                #TODO - implement the non-memoized approach for now.


            def main():
                # This is a tester function
                print('Value of calculate for n=4 is: %s' % calculate(4))
                print('Value of calculate for n=12 is: %s' % calculate(12))


            if __name__ == '__main__':
                main()

    * Once the package works, import the calculate function using a new module called tester_module.py as such:

            import sys
            from FibonacciCalculator.fibonacci_calculator import calculate


            def main():
                number_to_calculate = input('Please enter the fibonacci value you wish to calculate: ')
                print('The value is: %s' % calculate(number_to_calculate))


            if __name__ == '__main__':
                main()

    * The ultimate project layout will look like:

            tester_module.py
            FibonacciCalculator
                \__init__.py
                \fibonacci_calculator.py

### More Homework if You Want:
* Crank out some HackerRank exercises: https://www.hackerrank.com/domains/python/
    * You might need to delve more into lists, dictionaries and strings.