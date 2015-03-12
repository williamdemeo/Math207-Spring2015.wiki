If you have general questions about the course, or its content, please edit this page using the Edit button above, and type your question in the box that appears.  Your professor will be notified immediately that you have edited this page, and should post an answer within 24 hours.

(If you don't see an Edit button, it means you have not yet logged into your GitHub account.  If you don't have a GitHub account, consider creating one---it's free!)

------------------------
**Question 1** 

Why should I bother posting a question here when I could just as easily email the professor?

**Answer** 

If you post a question here, the answer will also be posted here and will therefore be available to other students who might have the same question.  Also, your professor prefers to use a public forum to answer questions about the class, so if you ask your question here the response time will usually be faster than if you use email.

------------------------
**Question 2**

Do you think it would be a good idea to use GitHub's Issue system as a place for asking questions? Everyone is still able to see everything, plus then you can search the questions and see if yours has been asked a lot easier. Plus, then you don't have to worry about people editing other parts of this wiki page that they shouldn't be editing (like Question 1, for instance).

**Answer**

Yes, I thought about using the issue system for questions, and it seems like a good idea.  However, I thought students might be more reluctant to ask a simple question if it meant they had to make it an "issue"---seems too serious.  In any case, everyone is certainly welcomed to use the issue tracker and open a new issue to post a question (or raise an issue).  If that's what students decide to use, that's fine with me!

------------------------

**Question 3**

So I know its vital to understand how everything works for this material. I have a couple of things I think I have correct but want to make sure. Is it true that for something to span a vector space, you can check that by seeing if the determinant is not equal to 0 because that means that it is linearly independent?
Same with a basis, you can check that it is linearly dependent by either row reducing and checking if you can make all of the constants =0 (independent) or a unique solution (dependent) or you can check that the augmented matrix has a non zero determinant (independent).

I guess what I’m asking is when can you use the non zero determinant as a check for linear independence? And are there any other ways, besides seeing more vectors than allowed in a space, to see right away that something is linearly dependent?

Sorry for the late message, I’m studying for the quiz cause this material just isn’t clicking like the other things we have learned.

**Answer:**

It's understandable that this isn't clicking as easily as the stuff
you have learned before.  As I mentioned in class, the material gets
more abstract now, and will require more thought and practice.

To answer your question, there is only one situation in which you can
check if a set of vectors is independent using the determinant.
Namely, if you are given a set of vectors of length n, then there must
be exactly n vectors in the set.  This is clear because you can't even
compute the determinant unless you have a square matrix.

It's true, the determinant is useful if all you want is a yes/no
answer to the linear independence question for a set of n
vectors of length n.  However, as soon as you have n-k vectors of
length n, with k>0, then the determinant is useless, since you can't
form a square matrix with such a set of vectors.  And what if you're
asked to write down a precise linear relationship among the vectors?
Again, the determinant is useless, since it only gives you a yes/no
answer indicating whether or not the vectors are independent.



