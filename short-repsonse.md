# Short repsonse questions
### Q1: If you are collaborating with a classmate what is the first thing that each of the team members needs to do? Why is it important to do this step?
##### Hint: After this step each team member would have diverged from the main branch!
The step both members would need to do is:
```
git branch <branch name>
git checkout <branch name>
```
Without doing this step it could lead to some overlay in the code, leading to more bugs and things the developers would need ot fix.
### Q2: Why do developers use branches?
Developers use branches in other to try things wihtout effecting the main branch.
### Q3: What is git? What is github? How does git and github work together?
- Git is a place where you can track changes, and serve as a version control
- Github is a place where you can store, share and write code
- Combined they allow easy version control and a place to share your work
### Q4: What is wrong with the following command sequence?
```
git commit -m "saving work"
git add .
git push
```
The problem with this code is its orde. They have all the right commands but the order is supposed to be:
```
git add .
git commit -m "saving work"
git push
```
If they mess up the order then the final code "git push" wont work.
