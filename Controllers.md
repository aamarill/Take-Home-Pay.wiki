# Summary
This page describes each controller and its methods in detail.

# Application Controller
Summary goes here...

## Methods
### after_sign_in_path_for(resource_or_scope)
This method specifies the path to redirect to after signing in. This method executes after signing in. This redirecting method is necessary because the `root` path is the path to creating a new session. So, without this method, Rails would try to render a new session but Devise would redirect to the `root` since a user is already signed in so Rails would try to render the `root` session which, again, that's the `new session` view. In short, without this method, Rails goes through an infinite loop of redirections. 

# Statements Controller
This controller is in charge of handling all actions related to the statements. For example, showing all of the user's statements, creating and deleting statements etc.

## Methods

### index
### new
### create
### show
### destroy
### get_statement
### verify_user


