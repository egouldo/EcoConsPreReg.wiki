# The initial preregistration phase

## The first iteration of preregistration

1. Edit the document with your responses to the template items

- View the document in GitHub [here](https://github.com/egouldo/VEFMAP_VEG_Stage6/blob/master/analysis/preregistration_template.Rmd) 
- Click on The 'edit document' button:
![Screen Shot 2020-05-10 at 6 29 33 pm](https://user-images.githubusercontent.com/8400682/81494459-791b7080-92ec-11ea-979b-900317b4a9b6.png)
- You will be able to edit the document directly in GitHub, Edit away!

2. Commit changes

- If you are finished, or ready to save your changes by 'committing' them, commit by scrolling underneath the document editing window. There will be a box called "commit changes", enter in the commit message box the following:
- Your message should contain the following: `Initial Preregistration #IssueNumber`. Tag the Preregistration GitHub issue number in the commit message (For this repository, it's `#17`).
- Fill out the additional description box briefly describing the changes you just made
- Click "commit"

![Screen Shot 2020-05-18 at 12 19 29 pm](https://user-images.githubusercontent.com/8400682/82168463-2b14f700-9902-11ea-95a0-21fe385629bb.png)

# Incrementally Updating the Preregistration Plan

## Moving from general to specific: Incrementally updating the preregistration

You will likely find that some items on the template cannot be answered just yet.
One reason being that the level of detail required to adequately answer the template item just isn't clear yet, and more thought and time is needed, or you need to be further along the modelling process to be able to adequately answer the question. Another reason is that downstream decisions might depend on some preliminary investigations of the data -- for example, you might need to explore the shape of a measured variable before you can properly specify the full model. 

In the latter situation, where possible, you can preregister your preliminary analysis: describing what the preliminary analysis entails, providing a short and relevant list of plausible outcomes, and describing for each of those possible outcomes how the dependent or down-stream decision-point will change depending on the outcome.

## Using GitHub to update the plan

We will use GitHub to track amendments to the preregistration for the two situations described above ( a) adding more detail, answering incomplete questions; b) Responding to findings of a preliminary analysis already described in your preregistration).

To make the changes to the preregistration document, follow the same instructions as for creating the initial preregistration above - simply edit the preregistration in GitHub, and commit the changes.

As for the situation where you are responding to findings of a preliminary analysis that you have already described in your preregistration, see the below sections on `Moving from planning to doing` and `Shifting back to planning from doing`.

# Moving from planning to doing

Before you begin to do or start anything you've planned within your preregistration, you **must** create a GitHub issue for that item, phase, or step in the modelling process, follow these steps:

1. View the preregistration document in Github, and click on the line-numbers on the left to highlight the PRT item text, as well as your response to the item. For example, let's say you want to start working the model checking, you would highlight the following in the document. Note that once you've highlighted some lines, a little box with an ellipsis appears on top of the lines numbers.
![Screen Shot 2020-05-13 at 1 06 25 pm](https://user-images.githubusercontent.com/8400682/81767208-2d9ad980-951b-11ea-8f59-6d6f583eb155.png) 
2. Click on the tiny box with the ellipsis, and a pop-up dialogue box will appear with 4 options: `Copy lines`, `Copy permalink`, `View git blame`, `References in new issue`. Select the last option `Reference in new issue.`
![Screen Shot 2020-05-13 at 1 06 58 pm](https://user-images.githubusercontent.com/8400682/81767344-80749100-951b-11ea-8b76-1e829528973a.png)
3. This will open up a new window with a new GitHub Issue for you to complete. Note that part of the issue description has already been filled out for you, this is a reference to the lines you just highlighted: 
![Screen Shot 2020-05-13 at 1 07 30 pm](https://user-images.githubusercontent.com/8400682/81767518-ef51ea00-951b-11ea-9398-18fffdcbbeae.png)
Which is cool, because if you open the `Preview` tab to view the preview of your issue, it will look like this:
![Screen Shot 2020-05-13 at 1 17 21 pm](https://user-images.githubusercontent.com/8400682/81767585-1c9e9800-951c-11ea-9d2c-46d2faf6368a.png)

Add any further information or technical details about going forward and working on this task, as necessary. Create the issue. Any work, and subsequent commits on this topic should be tagged with the issue number. We now have a mechanism for linking your actual analysis and actions to the planned analysis in the preregistration document.

## Dealing with unexpected outcomes, and changing plans: Shifting back to planning from doing

Sometimes assumptions are violated, or there are other unexpected outcomes of preliminary analyses, and you will need to change plans. How do we deal with this?

- Add the URL to the relevant GitHub issue under the corresponding Preregistration Item.
- Add any the URL for any linked commits to the Preregistration Item. 
- revise the Preregistration, where necessary by editing the Preregistration document in GitHub, as per previous instructions.
- Commit the changes with the following commit message header:
- Describe the trigger for the Preregistration revisions in brief detail within the commit message body, adding the link to the relevant GitHub issue containing the tagged commits that triggered the revision.

# 'Living preregistration' - tracking changes to the Preregistration Draft with GitHub

We will leverage [GitHub's tagging and release feature](https://help.github.com/en/github/administering-a-repository/releasing-projects-on-github) in conjunction with [Semantic Versioning]((https://semver.org/)) to document and track changes to the preregistration document. I have an example workflow to demonstrate what this might look like:

![Screen Shot 2020-05-18 at 9 27 47 pm](https://user-images.githubusercontent.com/8400682/82208252-8b318a80-994e-11ea-93b8-c6b7c762c268.png)

Click on [this link](https://app.lucidchart.com/invitations/accept/ef93ef64-288f-42b1-9094-289897bea016) to visit a clearer version of the diagram above.

I (Elise) be responsible for tagging, releasing and versioning the Preregistration on GitHub, so the instructions here are a) mostly here for myself, and b) for my manuscript.

Note that anything up until the complete preregistration should be additionally tagged as a 'pre-release'.

Instructions for creating releases are here: [https://help.github.com/en/github/administering-a-repository/managing-releases-in-a-repository](https://help.github.com/en/github/administering-a-repository/managing-releases-in-a-repository).

Prereg Change or Action | GitHub Mechanism | Semantic Versioning|
------|-------|--------|
Incremental Change, e.g. respond to new question. | Tag and Release | `Minor` increment. |
Initial Preregistration complete. Note that 'complete' needs to be decided. Is complete after all preliminary and investigatory analyses have been done and the final Preregistration is complete, or is it the first iteration, where no more items can be filled out until some initial analyses are undertaken? | Tag and Release | `Major` increment to `1.0.0` |
Major change to a complete Preregistration -- no looking or analysing at data | Tag and Release | `Major` increment `>1.0.0` |
Linking implemented work to the Preregistration Item | Update Preregistration with GH Issue Link and all relevant commit hashes pertaining to that Preregistration Item + Commit. Tag and Release that preregistration commit. | `Minor` increment. |
Adapting the Preregistration on the basis of results from preliminary or investigatory analyses |  Update Preregistration with GH Issue Link and all relevant commit hashes pertaining to that Preregistration Item + Commit. Respond to dependent incomplete Preregistration Items or Update existing / already completed Preregistration Items + Commit. Tag and Release | `Major` increment. 
