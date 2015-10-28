#Pivotal

We should all be working on Pivotal, and will no longer be using Github issues. What this means is that we will need to adapt our workflow as follows.

#Steps

1. Either find the story you want to work on or request our scrum master to create one.
2. When you are ready to begin work click on the `Start` button.
3. Create a local branch `git checkout -b feature/my-feature`.
4. Once finished make sure the commit you push has the following in the body of the comment `[Finishes #ID]` where ID is the pivotal story id.  However, _**if the story is not completed**_, you can still reference the story by having `[#ID]` as part of your commit body, e.g. `This is part of the tasks in story [#17878342]`. NB. Also see the [Commit Messages Section](https://github.com/andela/limber/wiki/Git-and-Github-workflow#commit-messages).