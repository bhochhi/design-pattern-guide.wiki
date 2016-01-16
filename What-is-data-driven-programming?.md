Terms:
data-driven design
data-driven programming
data-oriented design
object-oriented design
object-oriented programming
domain-driven design

Does data driven design takes you to data driven programming or data oriented programming? DDP and DOP, both is data centered so is OOP. 

We use data driven techniques all the time without giving much thought to it. 

Think how you change your design best of the user feedback, may be using A/B testing. I think that is Data-driven design.

Based on the data access pattern, you design your database. Similarly, based on how data is accessed and manipulated for better performance you need to design your data data-structure, which I call data oriented design. 

Adapting abstract data type design methods to object-oriented programming results in a data-driven design.[2] This type of design is sometimes used in object-oriented programming to define classes during the conception of a piece of software.

When doing data driven programming, one clearly distinguishes code from the data structures on which it acts, and designs both so that one can make changes to the logic of the program by editing not the code but the data structure. 

Data driven 

Data driven programming is a programming model where the data itself controls the flow of the program and not the program logic. It is a model where you control the flow by offering different data sets to the program where the program logic is some generic form of flow or of state-changes. Consider following example:


#####non-data driven
```
data_lloyd = {'name': 'Lloyd', 'lives': 'Alcoy }
data_jason = {'name': 'Jason', 'lives': 'London' }
go = function(x) 
    if x.name == 'Lloyd' 
    then 
        print("Alcoy, Spain") 
    else 
        print("London, UK") 
end
```

#####data-driven
```
data_lloyd = {'name': 'Lloyd', 'lives': function(){ print("Alcoy, Spain") }
data_jason = {'name': 'Jason', 'lives': function(){ print("London, UK") }
go = function(x)
    x.lives()
end
```

You can see the output of the program is determined by data being passed. So, data is controlling the program flow. 
