Welcome back to F5CA Python 002. Today we're going to practice working with Python sequences starting with lists (as we didn't get to them last time), dictionaries and tuples; if we have time, we'll end by looking at a more comprehensive example of an actual Python program - we'll attempt to get the current memory usage of a BIG-IP via a tmsh command into a JSON structure. 

Like last time, we'll focus most of our time in Katacoda, with exception to the last exercise.

# Administrative Stuff
Please feel free to use me as a resource if you are stuck / having issues with Python or your personal projects. You can reach out to me in MS Teams, Skype, or email: c.zacny@f5.com.

# Setup
If you didn't setup an account for Katacoda last time, please create an account at: [https://www.katacoda.com](https://www.katacoda.com), as this is the tool we'll be using today.

# Introduction to Sequences via Lists
Scenario [https://www.katacoda.com/chriszacny/scenarios/f5ca-python002-lesson2-sequences](https://www.katacoda.com/chriszacny/scenarios/f5ca-python002-lesson2-sequences)

# Dictionaries and Tuples
Scenario: [https://www.katacoda.com/chriszacny/scenarios/f5ca-python002-lesson3-dictionaries-tuples](https://www.katacoda.com/chriszacny/scenarios/f5ca-python002-lesson3-dictionaries-tuples)

# Introduction to Python Object Oriented Programming via tmsh
Scenario: Demo

Given everything we've covered, consider the case that I want to parse the output of:

`tmsh show /sys memory`

Into a well-formed JSON structure. I will demo what I come up with; try it out yourself. Can you parse the above output into something like:

`{'Other Memory Used': ('72', '72', '73'), 'Swap Used': ('13', '12', '13'), 'TMM Memory Used': ('9', '9', '9')}`

See https://github.com/chriszacny/f5capy002/blob/master/BIGIPMemoryExporter/memory_file_parser.py for my initial example. This example has several flaws; can you spot some? We will cover a more robust, "productionized" version next time.
