## Before you begin,
Video triumphs over text and static images, so it would be really helpful for you if you checked out Andrew Ng's tutorial on Linear Regression on one variable. / 

***

[Andrew Ng - Linear Regression One Variable](https://www.youtube.com/watch?v=kHwlB_j7Hkc)

***


Linear regression is one of the most famous way to describe your data and make predictions on it.
For example, if you are collecting real-estate information because you want to predict the house prices given, say, the size in square feet.

![](https://s3.amazonaws.com/images.internalpointers.com/2016/03/house-feet-price.svg)

***

Given your input data, how can you predict any house price outside your initial data setpre? For example, how much a 1100 square feet house is worth? Linear regression will help answering that question: you shrink your data into a line (the dotted one in the picture above), with a corresponding mathematical equation. If you know the equation of that line, you can find any output (y) given any input (x).

## Notations
When you gathered your initial data, you actually created the so-called training set, which is the set of housing prices. The algorithm's job is to learn from those data to predict prices of new houses. You are using input data to train the program, that's where the name comes from.

![](https://s3.amazonaws.com/images.internalpointers.com/2016/04/linear-regression-scheme.png)

The training set of housing prices is fed into the learning algorithm. Its main job is to produce a function, which by convention is called h (for hypothesis). You then use that hypothesis function to output the estimate house price y, by giving it the size of a house in input x.

## Hypothesis function
The hypothesis function must have a formula, like any other function in the world. That is:

hθ(x)=θ0+θ1(x) \
Theta's (θi in general) are the parameters of the function. Usually the theta subscript gets dropped and the hypothesis function is simply written as h(x).

That formula might look scary, but if you think about it it's nothing fancier than the traditional equation of a line, except that we use θ0 and θ1 instead of m and q. Do you remember?

f(x)=q+mx \
In fact the hypothesis function is just the equation of the dotted line you can see in the picture 1.

In our humble hypothesis function there is only one variable, that is x. For this reason our task is often called linear regression with one variable. Experts call it also univariate linear regression, where univariate means "one variable".

## Cost function
Well, at this point we know that there's a hypothesis function to be found. More precisely we have to find the parameters θ0 and θ1 so that the hypothesis function best fits the training data. If you recall how the equation of a line works, those two parameters control the slope and the height of the line. By tweaking θ0 and θ1 we want to find a line that represents at best our data. Picture 3. below shows what I mean:
![](https://s3.amazonaws.com/images.internalpointers.com/2016/03/values-of-theta-linear-regression.svg)
From a mathematical point of view I want that, for each i-th point in my data set, the difference hθ(x(i))−y(i) is very small. \ Here hθ(x(i)) is the prediction of the hypothesis when it is input the size of house number i, while y(i) is the actual price of the house number i. If that difference is small, it means that the hypothesis has made an accurate prediction, because it's similar to the actual data.

The operation I described so far is a part of the so-called mean squared error function (MSE), a function that does exactly what we want: it measures how close a fitted line is to some data points. The smaller the MSE, the closer the fit is to the data. Actually there are many other functions that work well for such task, but the MSE is the most commonly used one for regression problems.

If I plug our data into the MSE function, our final formula looks like that:

MSE=1/2m∑i=1m(hθ(x(i))−y(i))2 \
Note the 12m and the summation part: we are properly computing a mean. That 2 at the denominator will ease some calculations in future steps. Also, the squaring is done so negative values do not cancel positive values.

Let me now expand the above equation. Since

hθ(x(i))=θ0+θ1x(i) \ 
then

MSE=1/2m∑i=1m(θ0+θ1x(i)−y(i))2 \ 
By convention we would define a cost function (aka loss function) J that is just the above equation written more compact:

J(θ0,θ1)=1/2m∑i=1m(θ0+θ1x(i)−y(i))2 \ 

Now, we want to find good values of θ0 and θ1, so good that the above cost function can produce the best possible values, namely the smallest ones (because small values mean less errors). This is an optimization problem: the problem of finding the best solution from all feasible solutions. It can be written as

θ0,θ1 minimize J(θ0,θ1) \

Let's now feed our theoretical function with some real data. To better understand how the cost function works I will temporaly set θ0=0 so that our hypothesis function looks like

hθ(x)=θ1x \ 
and the minimization task like \ 

θ1minimize J(θ1) \ 

This will help a lot with cost function visualization: keeping θ0≠0 would require a three-dimentional plot that initially would be a source of annoyance. Just remember: with θ0=0 the hypothesis function becomes a line passing through the origin (0,0), while θ1 controls the slope.

## Cost function with one variable
![](https://s3.amazonaws.com/images.internalpointers.com/2016/03/cost-function-one-variable.svg)

Changing the values of θ1, namely changing the slope of the hypothesis function produces points in the cost function.

For example, with θ1=1: \ 

J(θ1=1)=1/2m∑i=1m(hθ(xi)−y(i))2 \ 

since θ0=0 I can write the hypothesis function like that:

J(θ1=1)=1/2m∑i=1m(θ1(xi)−y(i))2

Now let's plug some numbers in:

J(θ1=1)=1/6[(1⋅1−1)2+(1⋅2−2)2+(1⋅3−3)2]

J(θ1=1)=1/6[(0)2+(0)2+(0)2]

J(θ1=1)=0

In words: for θ1=1, the cost function has produced a value of 0. Let's try with the other two values:

J(θ1=0.5)=1/6[(0.5⋅1−1)2+(0.5⋅2−2)2+(0.5⋅3−3)2]≅0.6 \  J(θ1=0)=1/6[(0⋅1−1)2+(0⋅2−2)2+(0⋅3−3)2]≅2.3

In picture 4. you may find the values 0, 0.6 and 2.3 plotted as full dots on the cost function. The empty ones are values from other theta's, not shown in the hypothesis function but computed separately: they reveal that the cost function is actually a parabola with its minimum at 0.

You can read the whole picture in reverse: every point of the cost function corresponds to a specific slope of the hypothesis function. We decided to take the best value, namely the minimum of the cost function. Looking at the curve of the cost function, the value that minimizes J(θ1) is θ1=1: that value means the best slope of the hypothesis function for our particular training set.

## Further Reading
* [Andrew Ng](https://www.coursera.org/learn/machine-learning)
* 
* [Univariate Linear Regression](https://github.com/ritchieng/ritchieng.github.io/blob/master/machinelearning/ml_one_variable_linear_regression.md)