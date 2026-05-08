Day 01:

what is oop?(Object oriented programming)--Paradign--pgm Approch

Scripting programming paradign
Procedural programming paradign
Functional Programming Paradign

# Scripting programming paradigm
a=10
b=20
c=a+b
print(c)

# Procedural programming paradigm(user defiened function/scripting)
derf my_add(a,b):
    return a+b
my_add(10,20)    

# Functional Programming Paradigm(Built-in functions/procedural/Scripting)
lst=[1,2,3,4]
res=0
for ele in lst:
    res+= ele
print(res)    

# Functional PPROCH
print(sum(lst))
print(list(map(lambda num:num+1,lst)))

lst1=[10,11,23,45,66,76,89]

# Modular programming Paradigm--modules +(Scripting,procedural,Function)

#   Object Oriented  Programing paradigm

- Person--
2 hands, 2 legs, 2 eyes , 1 nose....(atributes/data/Properties)--noun
Talk(),walk(),eat().......(Behaviours/Methods/tasks)-verb

1. classes and object
2. Atributes(Data) and Behaviour(Methods/methods/tasks)

- Classes: is a blueprint/template out of which  objects can be created or instantiated 
- Object is an instance of class

# calss creation
Car --class
Atributes:4 wheels, 1 steering,1 egine,4 seats, red clour
Behaviour: apply_break(),start_engine(),stop_engine(),accelearate()...reverse()

# creating car object
c1=car()
c2=car()
.
.
.
c100=car()



class class_name():
    attributes
    behaviours


class MyFirstClass():
    pass


ob1=MyFirstClass()
print(ob1)
ob2=MyFirstClass()
print(ob2)

# Adding the attribute to ob1 and ob2 separately / not adding to class

ob1.x=10
print(ob1.x)
ob2.x=11
print(ob2.x)

# when we want all the attributes to be availabale for ea ch instance created out of class then
- Self is a keyword which always points to the current object which being created
class car:
    def__init__(self,wheels_val,color_val,engine_val,seats_val):
    self.wheels = wheels_val
    self.color = color_val
    self.engine = engine_val
    self.seats = seats_val

# Creating car object
c1=car(4,'red','petrol',4)    --memory 101
c2=car(4,'blue','disel',2)    --memory 102

--  each object will be created in separate memory

# addding some behaviour to any class
# beahviour -task -verb-method(function defined inside a class)
    1.Instance method-self-method which gets created separately for each object
    2.class method-cls
    3.static methods-neither self,nor cls

class car:
    def__init__(self,wheels_val,color_val,engine_val,seats_val): (dunder/magic method)
    self.wheels = wheels_val
    self.color = color_val
    self.engine = engine_val
    self.seats = seats_val

    def start_engine(self):
        print(f"Engine started{self}")
    def stop_engine(self):
        print(f"Engine stoped for{self}")
c1=car(4,'red','petrol',4)
print(c1)
print(c1.start_egnine())


Day 02:

1.Encapsulation
2.Abstraction
3.Inheritance
4.Polymorphism

## Encapsulation:
- Binding the data and behaviour together
- using class--
class xyz:
    data
    behaviour

mebers of the class --data and behaviours

## Abstraction
- Hiding the information and showing only that information which id of intrest to the users.