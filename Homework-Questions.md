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

See also: [A Solution Using the Computer](https://github.com/williamdemeo/Math207-Spring2015/wiki/Computer-Algebra)


------------------------
**Question 5**

Problem 3 on HW from Section 4.6 asks us to find a basis for the column space for the matrix

[1 2 6]	

I'm not sure how to do this one since it is only 1 row...I tried to do the transpose and that didn't work either. How do you do reduced row echelon form with just one row/column?

**Answer**

Each column is a vector (of length 1).  You have three columns, so you have three vectors [1], [2], and [6].  They live in the vector space R.  The space R is one-dimensional---there is exactly one vector in a basis for the space.  So just pick one of the vectors to be the basis.  (Any vector will do, but WebAssign will probably (wrongly) complain if you use the vector [2] as your basis vector.)


--------------------------
**Question 6**

Problem 6 on the homework for Section 4.6 asks us to find a basis for and the dimension of the solution space of the homogeneous system of linear equations.

x + 4y − 2z = 0

−5x − 20y + 10z = 0

I got this answer right through guess and check, but I have no idea why this basis consists of two row vectors instead of two column vectors. It seems inconsistent with the answer to problem 4 of the same homework.

**Answer**

I agree with you.  This is inconsistent, and the basis vectors for this one would be more sensibly presented as column vectors.  I'm not sure why WebAssign wants them in row vector form.  All I can say is that it looks like the answer template was set up by default to accept two row vectors... though I realize that seems arbitrary because you can resent the answer template to whatever dimensions you wish.  So I guess I don't really have a good answer for this one.  Rest assured that, when it really counts in this class (e.g. on a test), such ambiguities will not arise.  I will accept your answers as rows or columns.  Unless I specifically state that you must give the answer as a row (col) vector, it doesn't matter which you use on the test.

--------------------------------------------

**Question 7**

I am working on the Section 5.2 Homework, Problem 1, and can't seem to get the right answer. 
u=(-4,0) v=(5,2)

a. I got this part right by following the formula provided

b. ||u|| I am using sqrt((-4)^2+(0)^2) = 4 and the answer is coming back wrong. I practiced another version where u=(0,-4) and 4 was the correct answer. What am I doing wrong? 

c. ||v|| I am using sqrt((5)^2+(2)^2) = sqrt(29) 

d. d(u,v) I am using sqrt((-4-5)^2+(0-2)^2)= sqrt(85) 

I followed the formulas given form the book and discussed in class and cannot figure out my source of error. 

**Answer**

Actually, you are not following the *correct* formula given in the book and discussed in class.  As explained in lecture, to compute length, you must use the inner product (which is not necessarily the dot product).  Since the distance d(u,v) is defined to be ||u - v||, the same comment applies to distance.  That is, use the inner product (not the dot product) to compute it.

---------------------------------------

**Question 8**

Re. Prob 4.4.57: I am not sure where to begin this problem. I know how to test if something is a subspace, but now how to test if two sets share the same subspace.

**Answer**

The problem asks whether the sets S<sub>1</sub> = {(1,2,-1), (0,1,1), (2,5,-1)} and S<sub>2</sub> = {(-2,6,0), (1,1,2)} span the same subspace of R<sup>3</sup>.

Probably the easiest way to solve this problem is to find a basis for the subspace spanned by a given set of vectors.  That is, if you are given a set S = {v<sub>1</sub>,..., v<sub>n</sub>}, you should be able to determine a basis for the subspace span(S) of R<sup>n</sup>.  (Put the vectors from S<sub>1</sub> in the **rows** of a matrix A and do row reductions to get the fully reduced RREF matrix.  Do the same for S<sub>2</sub>.)  

You can determine whether the sets span the same subspace of R<sup>3</sup> by checking whether you get the same fully reduced RREF matrices.  

-----------------------------------

**Question 9**

I know that S does not span R2 because there are three vectors and that's too many for R2...however, I don't know how to determine if it spans a line in R2 or a point in R2..this was also on a quiz and I don't remember ever learning how to know if it's a line or a point?

**Answer**

Careful!  Look again at the definition of span.  From your comment it seems you believe a set with more than two vectors cannot span R<sup>2</sup>.  This is false.  For example, the set S = {(1, 0), (0, 1), (1,1)} spans R<sup>2</sup>. 

As for your other question, a point is a zero dimensional space.  Only the zero vector spans a point.  Any nonzero vector (and all its scalar multiples) spans a line in R<sup>n</sup>.  In this example, all three vectors are scalar multiples of a single vector, so S spans a line.  In general, if you have a set of vectors, and k of them are linearly independent, then the set spans a k-dimensional subspace of R<sup>n</sup> (where n is the length of the vectors).  What geometric description you give to the space depends on k.  If k=1, the space is a line. If k=2, a plane.  Don't worry about geometric description for k greater than 2.

---------------------------------

**Question 10**

WebAssign HW Section 5.4 Problem 6 asks us to find the projection of the vector v = (6,4,2) onto the subspace S spanned by the vectors (0,1,1) and (1,1,0). I have worked through this problem several times, and I have even tried several similar problems with the "practice another version" button. I can do the example in the book correctly but these I have not gotten correct using the same method. I an wondering whether there is an error with WebAssign's answers for this problem?

**Answer**

Have you looked at example 5 in the book?  This problem is similar.  However, as I mentioned in lecture, example 5 is a little bit misleading because the vectors in that example are already orthogonal.  Therefore, to get an orthonormal set, you only have to normalize the vectors.  In the WebAssign problem, on the other hand, you must apply the full Gram-Schmidt procedure to find an orthonormal basis for S.  Assuming you have the correct orthonormal basis for S, call the basis vectors w1 and w2, then compute the projection of v onto S as follows: <v, w1> w1 + <v, w2> w2.  Did you try this?

-----------------------

**Question 11**

Problem 2 on the homework for Section 5.4 says,
 
"Determine whether the points are collinear. If so, find the line y = b + m x that fits the points. (If the points are not collinear, enter NOT COLLINEAR.)"

The points for my version of the problem are

(0, 3), (1, 6), (2, 9)

and I get the answer 3 + 3x, which WebAssign is telling me is wrong, but I have checked it a number of times.

**Answer**

Your answer is essentially correct, but they ask for an equation of a line, so your answer must be an equation of a line, not simply a function of x.  That is, you should enter "y = 3 + 3x" for your answer (without the quotes, of course).

--------------------

**Question 12**

Problem 9 on the 6.1 homework says:

Let T be a linear transformation from P2 into P2 such that T(1) = x, T(x) = 1 + x, and T(x2) = 1 + x + x2. Find T(2 − 6x + x2).

Do I set x=2, -6x=1+x and x^2=1+x+x^2? Would the answer be an ordered pair or a number? This problem doesn't make a lot of sense to me.

**Answer**

You are told that T is a linear transformation, so using the two linearity properties, we can write
T(2 - 6x + x^2) = 2 T(1) - 6 T(x) + T(x^2).  To evaluate the latter expression, note that the value of each factor involving T---namely, T(1), T(x), and T(x^2)---is given to you in the problem statement.

----------------------------------

**Question 13**

I got the right answer for Problem 5 of the Section 5.4 homework, but I'm not sure why it's right.  Could you please explain?  The question asks us to find the orthogonal complement of the space S = span{(0, -1, 1, 1)}.

**Answer**
Let B =  {(0, -1, 1, 1)}, so that S = span B.  Notice that S is a one
dimensional subspace of R<sup>4</sup>. (There is only one nonzero vector in the
set B.)  Therefore, the orthogonal complement of S must have dimension
3.  (Do you see why?)

Put the vectors of B into the columns of a matrix A.  Then the
transpose of A is the matrix A<sup>t</sup> = [0 -1 1 1].  The orthogonal
complement of S is the nullspace of A<sup>t</sup>, which is the set of all
vectors x with the property A<sup>t</sup> x = 0.

Now [0 -1 1 1] x = 0  implies that the first entry of x can be
anything (a free variable), and there are two other free variables, x<sub>3</sub>
and x<sub>4</sub>.  So let x<sub>1</sub> = r, x<sub>3</sub> = s, x<sub>4</sub> = t be the free variables.  Then x
has the form (r x<sub>2</sub> s t).  And since A<sup>t</sup> x = 0, we see that x<sub>2</sub> must
satisfy -x<sub>2</sub> + s + t = 0, so x<sub>2</sub> = s+t.  Therefore, the general
form of a solution to A<sup>t</sup> x = 0 is

x = r(1, 0, 0, 0) + s(0, 1, 1, 0) + t(0, 1, 0, 1)

where r, s, t are arbitrary real numbers.  Thus, a basis for the
orthogonal complement of S is {(1,0,0,0), (0,1,1,0), (0,1,0,1)}.

(This answer might appear to differ from yours.  That's okay, as long as both answers give a basis for the same space.)

---------------------

**Question 14**

In Problem 4 on the homework for Section 6.3, T is the projection onto the vector w = (3, 1) and we are asked to find the standard matrix A for the linear transformation T.

I'm not quite sure where to start for this problem... I know that proj of v onto u = (dot product of u and v over dot product of u with itself) * vector u
I did that and got (4/5, 4) for this problem. I just don't really know how to put that into a matrix A. Can you push me in the right direction? 

**Answer**

Recall that the standard matrix A for the linear transformation T is found by applying T to each of the standard basis vectors b<sub>1</sub> = (1, 0) and b<sub>2</sub> = (0,1).  Use T(b<sub>1</sub>) for the first column of A and use T(b<sub>2</sub>) for the second column of A.

----------------------------

**Question 15**

For Problem 6 on the homework for Section 7.1, I found the eigenvalues using the equation det(lambda-A) = 0 and solving for lambda. Then I tried to find the basis for the corresponding eigenspaces by plugging in lambda and solving (lambda - A)x = 0 for x using row reduction. However I got (1,1) and (1,2) and these values are wrong. When I tried to do the practice example it seemed like my signs for the basis vectors were wrong. Do you have any idea why this might be?

**Answer**

Good work.  You are using the correct method.  You probably just have a minor computational error.  I'll show you how to get B<sub>1</sub> and let you take it from there.  You correctly found lambda<sub>1</sub> = 3, and 3I - A is a matrix with first row (1, 1) and second row (-2, -2).  (Check that you get this result when you compute 3I - A.)  Row reducing leaves you with the matrix with first row (1, 1) and second row (0, 0), so let x<sub>2</sub> = s, the free variable.  Then x<sub>1</sub> + x<sub>2</sub> = 0 implies x<sub>1</sub> must be -s.  So a solution looks like (-s, s), so a basis is (-1,1).  Now try to get B<sub>2</sub> using the same method, and then try part (c). If you still have trouble, feel free to post another question.

----------------------------

**Question 16**

I am confused on finding the matrix A, as in the first two problems on the 6.4 assignment. I went back into my notes, and am not quite sure where the numbers are coming from. So, as I understand it, A = [T(b1) T(b2) T(b3)]. For the example we did in class, and the second problem on the homework, B' = {(1, 0, 1), (0, 2, 2), (1, 0, 0)} and T(x, y, z) = (x-y+2z, 2x+y-z, x+2y+z). 
So I would take the first column of B', b1, and perform the transform on it. 
   => 1-0+2(1) = 3
      2(0)+2-2 = 0
      1+2(0)+2 = 1
So the first column of A should be (3, 0, 1). However, in the notes, we have (1, 2, 1), and this is correct. 
I'm wondering what I'm doing wrong, or what steps I'm missing!
Thanks!

**Answer**

Good question.  This is actually a mistake that I made at the blackboard (which I could excuse as a notation clash).  What I meant was that, to get the matrix A in the standard basis, you must apply T to the standard basis vectors.  When T takes three arguments, x, y, z, the standard basis vectors are b<sub>1</sub> = (1, 0, 0), b<sub>2</sub> = (0,1,0), b<sub>3</sub> = (0,0,1).

In the problem in question, I made the unfortunate choice to use the labels b<sub>1</sub>, b<sub>2</sub>, and b<sub>3</sub> for the basis vectors from B' as well.  Sorry for the confusion.

To summarize:

+ To compute the "standard" matrix A representing the transformation T, apply T to the standard basis vectors and use the resulting vectors as the columns of A.

+ To compute the matrix A' that represents the transformation T in the basis B', that is, A' will satisfy the equation

[T(v)]<sub>B'</sub> = A'[v]<sub>B'</sub>, 

there are two ways.  Both involve the matrix P whose columns are the basis vectors in B'. 

To compute A', you could

1. apply T to the basis vectors in B', and then multiply by P<sup>-1</sup>, or alternatively,

2. compute A' = P<sup>-1</sup>A P.

I recommend you take a small 2x2 example and try it both ways to see that you get the same answer.

It is important to keep in mind that A is the matrix that represents T in the standard basis.  That is, A satisfies the equation 

T(v) = Av

whereas A' satisfies the equation

[T(v)]<sub>B'</sub> = A'[v]<sub>B'</sub>

Remember what this means: if you give me the B'-basis representation of a vector v, denoted [v]<sub>B'</sub>, then I can give you the B'-basis representation of applying T to v by computing A'[v]<sub>B'</sub>.