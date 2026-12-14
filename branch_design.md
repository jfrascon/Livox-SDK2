# Branch design

I keep three branches so I can follow Livox, maintain the SDK I use day to day, and try changes in my own projects.

## master

This branch mirrors the official Livox SDK2 `master`. I fetch from `upstream` and update it with `git merge --ff-only upstream/master`. It gives me a clean base for comparing changes and for creating a branch when I want to send a pull request to Livox.

## main

This is the default branch of my fork and the SDK I normally use with `livox_ros_driver2`. It starts from the official code and includes upstream pull requests that I think are worth using before Livox merges them. When I integrate a PR, I add its entry to the final section of the README in the same commit.

When Livox releases changes I want to use, I update `master` from `upstream` and then merge `master` into `main`.

## develop

This branch starts from `main` and includes changes I want to try or use in my own projects before deciding whether to keep them in my usual SDK. When I update `main`, I switch to `develop` and run `git merge main`. That brings in the changes I already selected for everyday use while keeping the work I am trying in `develop`.

For a contribution to Livox, I create a separate branch from the official `master`. I can merge that branch into `develop` to use the change locally while Livox reviews it.
