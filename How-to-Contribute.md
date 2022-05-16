# About
If you would like to contribute to the project, here is a good guide to be successful. 

_Note:_ This guide assumes you have already set up the project locally. If you do not know how to do so, refer to the Readme in the repository.

Lets get started!

# Steps 
## Picking an issue 
Navigate over to the Github Issues page and pick the issue you would like to address. If you are trying to fix an issue that does not exist, create the issue, and add labels as you see fit. Make sure to include adequate documentation for the issue. 
## Project Management 
Make sure to assign the issue to yourself. Add it to the In progress section in the Pomdoro Timer project board
## Branching 
Create a new branch off of main. Make sure that the branch conforms to the branch guidelines.
> In case your forgot, the branch format must be of the form: `(feature|bugfix|meeting_notes|admin)/DESCRIPTION_OF_BRANCH`
## Work Locally
Run `git pull` to make sure you have an up to date version of the repo, and then switch into the branch you created (`git checkout <YOUR BRANCH NAME>`). Make your edits and commit often. 
## Linting, Testing, Documentation
While working, make sure to adequately test with Jest unit tests, follow the style guidelines enforced by our linter, and document code. Reviewers will be extensively looking at these things, so make sure to include all of them for the changes you make.
> To run Jest tests: `npm run test`
> 
> To run the linter: `npm run lint`
> 
> To generate documentation: `npm run doc`


## Before making a Pull Request 
When you think you are done with your changes, double check to make sure your unit tests pass (even the coverage check), the linter does not point out any style mistakes, and your documentation coverage report is at 100%.

>To access the documentation coverage report, open "/docs/index.html" in any browser of your choice and clicking the Source button in the top left. Make sure to generate the documentation before to get the most up to date files :)


 Comment any lines of code you find confusing. Finally, after this is all over, make sure to fetch the most up to date version of main (`git fetch main`) and merge your branch with it (`git merge main`). Fix conflicts and ensure your changes do not break anything. 

## Making a Pull Request 
Push your changes to Github with `git push`. Navigate to Github's Pull Request tab and create a new pull request. Select the branch you were working on as the "compare" branch. Create the Pull Request. The title of the PR should be the following format:
> \<Keyword\>: 2-3_WORD_DESCRIPTION_OF_CHANGES
> 
> where keyword is one of the following: 
> 
> - feat
> - fix
> - docs
> - style 
> - refactor
> - perf
> - test
> - build
> - ci
> - chore
> - revert

Fill out the body of the PR. Make sure to link the issue(s) closed by the Pull Request. Additionally, record a brief list of the changes you made (to help reviewers know what to look for) as well as any of the lint changes. Do not touch the checklist, as it is for the reviewers. 
 
## PR Review Phase 
To successfully merge into main, your code must pass all test cases and successfully pass the linter. Your branch name must follow the format listed above. The title of the PR must follow the style guide highlighted in the previous steps. Finally, you must get two successful approvals from teammates. While they are reviewing, they may ask you to change things. Here at Team 28, we always welcome new ideas and differences in thought. So if you have a specific reason to not change something requested, have a conversation and resolve it civilly.

## After PR Approvals 
After the PR has been approved, you are good to go! Just hit the big, green, squash and merge button, and you've successfully added to our app. Give yourself a pat on the back! The continuous deployment pipeline will minify your css and js files, generate documentation, and if the change is deemed big enough, create a new release for the application. To view the generated documentation, visit [here]( https://anshul-birla.github.io/PomoDoc/) at any time.
