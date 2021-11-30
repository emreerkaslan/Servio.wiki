# Glossary

1. Application: Application is the software product which people can access using internet and create, request or utilize various services.
1. Service: Service is a utility provided by real people of the community.
1. User: User is anybody using the application.
1. User Profile: User profile is definition of module and data representing online existence of users in the application and holding user specific data.
1. Account: Account is software reflection of the user profile.
1. Authentication: Authentication is a process where users provide relevant information to reach their user profiles and use the application with the signature of their user profiles/accounts.
1. Credit: Credit is a payment unit which can be used to buy application related services or can be earned by giving services. It is also a time unit.
1. Badge: Badge is a label of ranking automatically assigned to user by the application.
1. Community: Social group consisting of all the registered users of the application.
1. Event: Activity organized by any registered user of the application.

# Preliminary Requirements List

1. Guest users should be able to see services offered.
1. Users should be able to  sign up/to create an account in application by providing an email address and password.
1. Users should be able to log in to use application with their authenticated accounts by providing their accounts email address and password.
1. User accounts should hold email, name, password, services, credits, badge information.
1. There should be a create service section so that authenticated users can create customized services to offer.
1. Creating services section should provide editing on date and time of the service given and other rules of preference so that users giving service can display his/her rules about the service.
1. Homepage should display customized services and request for non-existent services.
1. There should be a section to create service request so that users can post service descriptions when they can't exactly find what they are looking for.
1. Customized services pages should list all of the details about service and service-giver.
1. User credits should increase by number of hours of any customized service they provide to other users.
1. User credits should decrease by number of hours of any customized service they get from other users.
1. Users with zero credits should be blocked from receiving services.
1. User with 24 credits should be blocked from giving services.
1. User profiles should show badges according to a ranking system which is based on sum of user total spent and total earned credits.
1. Services section should display request button and the description of the service so that users can request service from service givers.
1. Users should get notifications for the customized services they created when others request service.
1. There should be a requests page for each user so that they can see all the requests other users made for services given.
1. Requests page should contain admit and decline buttons so that users can admit or decline requests for service.

# Requirements Elicitation Question List

1. How many users are expected to use the application? 
1. How should users access to the application? 
1. What are the limitations of type of services that can be provided in the application? 
1. Who and how many person will be responsible for the moderation of the application? 
1. What is the conflict resolution policy? 
1. What information should be mandatory when signing up?
1. What information should be optional when signing up? 
1. What information should be mandatory when creating service? 
1. What information should be optional when creating service?
1. What is the maximum number of credits that any user can have? 
1. What is user interface design criteria? Is there a specific code of design to apply? 
1. What data should be kept about users and services? 
1. When user deletes his/her profile should the data of user and services be kept or deleted for good? 
1. What elements service template should include? 
1. What is the number of maximum hours that minimum component of any service can have?
1. What information should be asked to create a community event? 
1. What should be the available modes of notification? 
1. For what events, should users get notification by default?

# Requirements List

1. Guest users should be able to see services offered and community events.
1. Users should be able to sign up/to create an account in application by providing mandatory information of an email address, a password, a short bio, answers to questions of what the user is good at doing and what the user wants to learn and optional information of geolocation and profile picture.
1. Users should be able to log in to use application with their authenticated accounts by providing their account's registered email address and password.
1. Users should be able to renew their passwords by providing their registered email addresses so that if they happen to forget their passwords they can recover their user accounts and log in again.
1. Newly registered users should have the 'Newcomer' badge assigned to them.
1. Newly registered users should have 2 credits by default.
1. Authenticated users should be able to complain services, users, events.
1. Moderators of the application should be able to remove user accounts, remove services, remove events, cancel service requests, cancel events, monitor complaints.
1. Users should be able to follow other users.
1. Users should be able to unfollow users they already follow.
1. Users should get a notification showing the follower name and information that they are followed when they are followed.
1. Users should be able to a create customized services through the application by providing a geolocation, a date and time information, the number of credits required for the service given and other rules of preference.
1. Users should be able to make services recurring on certain times of the week while creating the service.
1. Users must provide date and time information for the service given and other rules of preference when creating customized services.
1. Users should be able to post request for service with the description of service, time of the service requested.
1. Users should be able to apply to fulfill service requests.
1. Users should be able to accept or decline applications for service requests they created.
1. Customized services should display all of the details about service and service-giver.
1. Services must be blocked automatically if its date and time is in the past. 
1. Service requests must be blocked automatically if its date and time is in the past.
1. Events must be blocked automatically if its date and time is in the past.
1. User credits should increase by number of hours of any customized service they provide to other users.
1. User credits should decrease by number of hours of any customized service they get from other users.
1. Users with zero credits should be blocked from receiving services until their credits are more than zero.
1. User with 24 credits should be blocked from giving services.
1. User credits must be blocked by the amount of credits which the service they applied for requires.
1. User credits must be blocked by the amount of credits which the service request they create has.
1. Authenticated user credits must be deposited back if user cancels service request or service is canceled/removed/blocked.
1. User badges should be calculated according to a ranking system which is based on sum of user total spent and total earned credits.
1. Users should be able to display services so that users can see services and authenticated users can request service from service givers.
1. Authenticated users should get notifications for the customized services they created when other authenticated users request service.
1. Authenticated users should be able to see all of the requests other users made for services given and approve or decline whichever requests they want with the condition that requests have no conflict in terms of calendar or credit.
1. Authenticated users should be able to message each other via application if both parties consent to receiving messages.
1. Authenticated users should be able to block another user from messaging to him/her.
1. Authenticated users should be able to create community events by providing a date, a time, location information and optionally maximum number of people who can attend to event.
1. Authenticated users should be able to see all events and their related date, time, location and quota information.
1. Users should be able to enroll to community events that are without a quota with no restrictions.
1. Users should be able to enroll to community events that are with a quota by providing 2 credits deposit if they have at least 2 credits.
1. Users should get their deposited credits which they deposited for events with quota back after 24 hours of the starting time of the event.
1. Event creators should be able to cancel deposits of the users who deposited credits to attend events if those users did not attend the event until after 24 hours of the starting time of the event.
1. Any single authenticated user should be able to provide a maximum of 10 customized services at the same time.
1. Authenticated users should be able to see list of past services they received with the details of service-giver, service, date, time, number of credits.
1. Authenticated users should be able to see list of past services they provided with the details of service-taker, service, date, time, number of credits.
1. Authenticated users should be able to see list of past events they attended with the details of event-creator, event, date, time, location,  list of attendees, quota if it exists, status of credit deposited if it is an event with a quota.
1. Authenticated users should be able to search services, other authenticated users and events by keyword.
1. Authenticated users should be able to evaluate the service they get after the service date and time by selecting a rating and optionally writing a comment.
1. Authenticated users should be able to edit services after they are created if no other user has applied for it yet.
1. Authenticated users should be able to edit service requests after they are created if no other user has applied for it yet.
1. Authenticated users should be able to edit events after they are created if no other user has marked attending to it yet.