###Strategy
***
**Problem**: Imagine you have Duck abstract class with methods like `public void quack()` or `public void fly()` and you want to create all kinds of ducks, like rubber ducks, wild ducks etc.. But not all of them can fly and not all of them quacks in the same way(but alot will).
Methods for alive ducks would look like this:<br> 
`public void fly(){`<br>
`      System.out.println("Duck is flying");`<br>
`}`<br>

``public void quack(){``<br>
``      System.out.println("Qua qua qua");``<br>
`}`<br>

You have to create like 50 different ducks classes.<br>
You got solution?<br>
Great now you have met with the client and he wants you to make two improvemnts in your project:<br>
1. He want all alive ducks to quack like this `System.out.println("Quaaa quaaaa quaaaa");`<br> 
2. He want `class Hunter` which will have method `public void shoot(Duck d)` which will change duck method fly from  `System.out.println("Duck is flying")` to `System.out.println("I cant fly anymore, %#$% hunter")`
<br>
<br>
<a href="https://github.com/jankowskip/DesignPatterns/tree/master/StrategyDuck"><b>Solution</b></a><br>
<br>
<a href="https://en.wikipedia.org/wiki/Strategy_pattern"><b>More informations about Strategy design pattern</b></a><br>


