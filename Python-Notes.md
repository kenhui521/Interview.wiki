# A. Basics
### 01 - Introduction
* **print("String")**
* **help()**
> Return a detail help page

* **dir()**
> Return a list of valid attributes for that object

### 02 - In & Outs
* **input("Ask for input")**

They are showing same result:
* **print("My name is Ken.")**
* **print("{} is {}.".format("My name", "Ken"))**

### 03 - Things That Count
* **int()**
> Integer

* **float()**
> Float

* **try & except**
> `try:`
>     `our_num = int(user_num)`
> `except: `
>     `our_num = float(user_num)`

* ** len()**
* ** round()**
* ** "string"[index]**
* **
`def python2round(num):`
    `if round(num + 1) - round(num) != 1:`
        `return f + abs(num) / num * 0.5`
    `return round(num)`

## enumerate
enumerate takes a list and returns a list of tuples containing (index,item) for each item in the list

## range vs. xrange
* **range** - return a list, can be used in loop
* **xrange** - return a value, only be used in loop