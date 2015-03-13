**Example: Determining linear relationships among vectors**

Recall the following exercise from the homework:

4.4.1. Write the vector v = (−2, −6, 6) as a linear combination of the vectors in the set S = {(1, 2, −2), (2, −1, 1)}.

There are many ways to solve this problem using a computer, and while this will be of absolutely no use to you on the exams in this course, it can be handy when preparing for the exams as a way to check your handwritten work.  And now that I trust you have all had plenty of practice computing the row-reduced-echelon-form of a matrix, you needn't continue to torture yourself by carrying out these computations that have become routine and tedious. (If you don't see why we need rref for this, see the answer to Question 4 on the [Homework Questions](https://github.com/williamdemeo/Math207-Spring2015/wiki/Homework-Questions) wiki page.)

One very widely available piece of open source (free!) software that can do linear algebra is the [Python](https://www.python.org/) programming language.  You really don't have to be a serious computer programmer to be able to use Python effectively. It is what we call an "interpreted" language, which basically means you can interact with it as you would with a sophisticated calculator---enter a command and it spits out the result.

If you don't have [Python](https://www.python.org/)Python installed on your computer, that's okay---you can still try this example by visiting the site www.python.org and using the "interactive shell" which allows you to use Python through your web browser.

You can have Python compute the row-reduced-echelon form of a matrix with the function rref().  To solve the problem above, we put the vectors in the columns of a matrix, and compute the rref, as follows:  

    >>> import sympy
    >>> from sympy import Matrix
    >>> A = Matrix([[1,2,-2],[2,-1,-6],[-2,1,6]])
    >>> A
    Matrix([
    [ 1,  2, -2],
    [ 2, -1, -6],
    [-2,  1,  6]])

    >>> A.rref()
    (Matrix([
    [1, 0, -14/5],
    [0, 1,   2/5],
    [0, 0,     0]]), [0, 1])

This says that the coefficients are c1 = -14/5 and c2 = 2/5.

More information about the sympy module is at

http://docs.sympy.org/latest/modules/matrices/matrices.html?highlight=rref