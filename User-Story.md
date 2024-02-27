# Users
## Sign UP
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, first name, last name, a preferred password and an optional profile picture on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

## Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

## Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
      - So that I can easily log out to keep my information secure.

# Feature 1: Questions
## Create Question
- As a logged in user, I want to be able to post new questions.
  - When I click the Add questin button on any page:
    - I can write and submit a new question.
    - So that I can got answers, insights or suggestions from other users on Quora.

## Viewing Questions
- As a logged in or logged out user, I want to be able to view a selection of the most recent questions.
  - When I'm on the home page or /questions:
    - I can view all recently posted questions and its associated comments and answers.

- When I'm on the /questions/:name page:
  - I can view the content of the question, as well as the associated Comments and answers.
    - So that I can read and interact with the answers and comments of other users, and add my own questions or comments.

## Updating Questions
- As a logged in user, I want to be able to edit my quesionts by clicking an Edit button associated with the questions anywhere that question appears.

## Deleting Questions
- As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that question appears.

# Feature 2: Answers
## Create Answer
- As a logged in user, I want to be able to post new answers.
  - When I'm on the questions/name page, when click Wrie An Answer button:
    - I can write and submit a new answers.
    - So that I can share my thoughts and insights with other users.

## View Answers
- As a logged in or logged out user, I want to be able to view all comments on a question
- As a logged in user, I want to be able to view all my answers on user/<int:user_id>/answer 

## Update Answers
wherever my answer appears, I want to be able to update my anwser when click on the edit button.

## Delete Answers
wherever my answer appears, I want to be able to update my anwser when click on the delete button.