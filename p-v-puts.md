(this post was written by my friend [Nicolle Quintero](https://github.com/nicollequintero), but it's in a private repo so I'm just copying and pasting it here)

# Understanding p vs puts

### Common objective:
Display information on the screen

### Default behavior:
* When you use p or puts, Ruby looks for the corresponding methods for that object
* p uses the method **inspect** 
    * commonly used for debugging purposes
    * by default, will display the class name and the list of the instance variables and their values 
    * Check out [ruby-doc.org](http://ruby-doc.org/core-2.1.2/Object.html#method-i-inspect) for more info
* puts uses the method **to_s**
    * commonly used for user display purposes
    * by default, will display the object's class and the object ID
    * Check out [ruby-doc.org](http://ruby-doc.org/core-2.1.2/Object.html#method-i-to_s) for more info

### Override behavior:
* If you create a `to_s` and/or `inspect` method for your class, using puts or p will call your own methods instead of the methods in the Object class
* Writing your own to_s method is common and even expected when you create new classes
* However, writing your own inspect method is not common (or good) practice, so think twice about that!

### Sample Implementation:

**DEFAULT BEHAVIOR** - p and puts call on the methods in the Object Class

```ruby
class Car 
  def initialize(make, model, color)
    @make = make
    @model = model
    @color = color
  end
end

p myCar => #<Car:0x007fd2b2c08370 @make="Honda", @model="Civic", @color="Black">
puts myCar => #<Car:0x007fd2b2c08370>
```


**OVERRIDE BEHAVIOR** - p and puts call on the methods defined in the Car class

```ruby
class Car 
  def initialize(make, model, color)
    @make = make
    @model = model
    @color = color
  end

  def to_s
    puts "You have purchased a #{@color} #{@make} #{@model} \nCongratulations! \nNo really, that's awesome!"
  end

  def inspect
    "You are probably debugging so I'm going to help you out. The Car class has an initialize method that must accept a make, model, and color upon instantiation. The object ID is 0x007fd2b2c08370. G'luck!"
  end
end

p myCar => #You are probably debugging so I'm going to help you out. The Car class has an initialize method that must accept a make, model, and color upon instantiation. This particular object is located at location 13242830948234 in your memory. G'luck!
puts myCar => #You have purchased a Black Honda Civic 
              #Congratulations! 
              #No really, that's awesome!
```


Bonus: Using print is very similar to puts. The major difference for our foundation, basic understanding purposes is that print does not go to the next line once it's finished displaying the output.