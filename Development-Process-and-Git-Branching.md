Given a project multiple users would be working on the code base at any given time. Following a Git Flow will help prevent confusions and conflicts. Here is a nice article on Git Branching -> [Read more](http://nvie.com/posts/a-successful-git-branching-model/)

### Main branches

There will be 2 long living branches 'master' and 'develop' and many issue related branches.

- Master 
 - stable / production ready
- Develop
 - quite stable
 - some times may be broken / incomplete - Ex: I may implement a feature using mock data as another developers feature is not complete.

### Deploy

- Master -> production after Amy's review
- Develop -> staging when ever necessary for testing

### Branch naming

Basically we would have 3 types of issues. We will give our branch names a prefix using them.

- Features -> (f)
- Refactoring -> (r)
- Bug fixing -> (b)

Then for any change, we will create a issue in the issue tracker. This gives us a issue number. We will use it with the prefix to pin point the issue.

Finally the branch name will have a short but meaningful name. This is for the quick reference and comes useful for the 'other developers' in the group.

For example

- f101_adding_solar_power
- r102_modifying_body_kit
- b103_fixing_oil_leak