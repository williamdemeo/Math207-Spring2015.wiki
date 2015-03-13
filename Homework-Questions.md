If you have questions about the homework, it's probably best to use the "Ask my teacher" link at the top right of each WebAssign exercise.  However, you are encouraged to edit this page using the green Edit button above, and type any general homework questions in the box that appears. (For example, you may have a question that pertains to an entire homework assignment, or you may have a question that you think one of your classmates could answer.)  

If you don't see an Edit button, it means you have not yet logged into your GitHub account.  If you don't have a GitHub account, consider creating one---it's free!

------------------------
**Question 1** 

Why should I bother posting a question here when I could just as easily email the professor?

**Answer** 

If you post a question here, the answer will also be posted here so that many students can benefit from it.  Also, the prof prefers to use a public forum to answer questions, so if you post here the response time will usually be quicker than if you use email.  Finally, posting here means it's possible for students to answer, and you might end up with an answer faster than if you had only emailed the prof.

----------------------------
**Question 2**

How can I enter subscripts, like s<sub>1</sub>, in WebAssign.

**Answer**

For the example s<sub>1</sub>, type the letter s, then type the underscore symbol _, which should put you in subscript mode.  Then type 1. Use the right arrow to exit subscript mode.

**or**

When you click inside of the answer section a tab opens up called the "calcPad". Click on the "function" heading and the upper left option is for underscore. The option shows a large square with a smaller "underscored" square next to it. Once you click on it the same two boxes appear in your answer section.

----------------------------
**Question 3**

WebAssign does not like my format. I am using the same format as the book. Question 1 (in HW 4.4) states: Write each vector as a linear combination of the vectors in S. The first one is S = {(1,2,-2),(2,-1,1)} and you are given z = (-8,-1,1). I set up my matrix and found the answer to be z = -2(1,2,-2)-3(2,-1,1). When I put my answer in WebAssign it tells me that "Your answer cannot be understood or graded". What is the proper format?

**Answer**

At least one of the questions specifies exactly how such answers should be formatted. It instructs you to name the vectors s<sub>1</sub>, s<sub>2</sub>, etc and to write your answers as linear combinations of these, say,  

(-2)s<sub>1</sub> + (-3)s<sub>2</sub> 

or what have you.

---------------------------------

**Question 4**
I've been working on the problem below for a while and can't find a solution. I'm so invested in it now I honestly don't care about the point, I just want to know what the answer is and what your recommendation is for the fastest way to find it.

4.4.1. Write the vector v = (−2, −6, 6) as a linear combination of the vectors in the set S = {(1, 2, −2), (2, −1, 1)}.


**Answer**

For this problem, you want to represent the vector v as a linear combination of the vectors s1 and s2.  That is, you need to find the coefficients c1 and c2 in the following system of equations: c1 s1 + c2 s2 = v.  My recommendation for the "fastest" way to do this is to use the method we went over in lecture: namely, construct the augmented matrix A = [s1 s2 v], where s1, s2, v are the *columns* of A (not the rows), and then reduce A using elementary row operations.  The only faster way I know of, besides using the computer, is to look for some immediately obvious linear relationships. For example, v might just be a scalar multiple of one of the vectors, say, v = 2 s1. (But for this problem, I don't see any obvious linear relationships.)

**A Solution Using the Computer**

There are many ways to solve this problem using a computer, which can be especially useful for checking your handwritten work.  And now that I trust you have all had plenty of practice computing the row-reduced-echelon-form of a matrix, you needn't continue to torture yourself by carrying out these computations that have become routine and tedious. So we should learn how to make the computer do the boring work for us!  I'll demonstrate this in the lecture after the break, but here's a brief intro:

One very widely available piece of open source (free!) software that can do linear algebra is the [Python](https://www.python.org/) programming language.  Don't worry, you really don't have to be a serious computer programmer to be able to use Python effectively. It is what we call an "interpreted" language, which basically means you can interact with it as you would with a sophisticated calculator---enter a command and it spits out the result.

If you don't have [Python](https://www.python.org/)Python installed on your computer, that's okay, you can still try the example below by visiting the site www.python.org and using the "interactive shell" which allows you to use Python through your web browser.

Assuming you do have [Python](https://www.python.org/) installed, as well as a Python module called [sympy](http://www.sympy.org/en/index.html), you can solve a linear system of equations by having Python compute the row-reduced-echelon form with the function rref().  

Here are the commands you would use for the example above:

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