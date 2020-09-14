## Iteration 2 Plan
**Goal**: Improve the navigation and page layout, and add an ending date for voting on a poll. 
Externalize configuration data for security and portability.
## Features
1. Has an ending date for voting
2. Add two methods in Question class:
   - `is_published` returns true if the current date is on or after the question’s publication date.
   - `can_vote` returns true if voting is currently allowed for this question
3. Create unit tests for `is_published` and `can_vote`.
4. If someone navigates to the polls detail page for a poll where voting is not allowed, redirect them to the polls index page and show an error message.
5. Improve navigation.
   - On the polls index page, add “vote” and “results” links for each question.
   - Only show the “vote” link for a poll where voting is allowed.
   - On the polls detail page, add a “Back to List of Polls” link so a person can go back without voting. You can use your choice of text instead of “Back to List of Polls”.
   - On the voting results page, also add a “Back to List of Polls” link.
6. Improve the appearance of the voting results page. Make the votes align in a column, omit the word “votes” after the count – it’s redundant, remove the bullets.
7. Index page - show all published poll questions, not just 5 most recent.
   - Sort them so that the newest questions are first
8. Externalize configuration data.

## Acceptance Criteria
1. Web Application can run, the index page should show all published poll questions.
2. Web Application pass all unit test.
3. Styling the nice web and easy to read with CSS.
4. Users cannot see the polls that voting is not allowed although they navigate to the polls.

## Retrospective and TA Suggestions
to be added.