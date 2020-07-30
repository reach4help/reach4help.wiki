# 2020 Redesign Techical Specification

## Table of Contents

1. [Introduction](Introduction)
   1.1. Proposal
   1.2. Technical Introduction
   1.2.1. Purpose
   1.2.2. Scope
   1.2.3. Acronyms and Abbreviations
   1.2.4. Summary
2. [Use Case Diagram](USECASES-Use-Case-Diagram)

## Use Cases and Collaboration Diagrams / Figma Flow

1. [Use Case Summaries](USECASES-Use-Case-Summaries)
2. Base User // Common Functionality

   1. [View Public Shareables](View-Public-Shareables)
   2. [Search Public Shareables](Search-Public-Shareables)

3. Unauthorized User

   1. [Login](Login)
   2. [Register](Register)
   3. [View Private Solicitations WITHOUT Private Data](View-Solicitation-No-Data)
   4. [Search Private Solicitations WITHOUT Private Data](Search-Solicitation-No-Data)

4. Authorized User
   1. Solicitations (Was "Request")
      1. [Create New Solicitation](Create-New-Solicitation)
      2. [View Private Solicitations WITH Private Data](View-Solicitation-Yes-Data)
      3. [Search Private Solicitations WITH Private Data](Search-Solicitation-Yes-Data)
      4. [Timeline Interactions with Shareables](Timeline-Interactions-Shareable)
   2. Shareables
      1. [Create New Shareable](Create-New-Shareable)
      2. [Timeline Interactions with Shareables](Timeline-Interactions-Shareable)
   3. Timeline
      1. [Interact with Solicitation Timeline](Timeline-Interactions-Solicitation)
      2. [Interact with Shareables Timeline](Timeline-Interactions-Shareable)
   4. Communicate with Other User
      1. [Send and Receive Messages](Send-and-Receive-Messages)
      2. [Respond to Solicitation](Respond-to-Solicitation)
      3. [Respond to Shareable Privately](Respond-to-Shareable-Privately)
   5. Notifications
      1. [View Notifications](View-Notifications)
      2. [Use Notifications -- eg. Navigation](Use-Notifications)
   6. Account Profile
      1. [Administer Account Profile](Administer-Profile)
   7. Organization User
      1. [Create Shareable](Create-Shareable)
      2. [Edit Profile](Edit-Profile)
      3. [Communicate With Other User](Communicate-With-Other-User)
   8. Admin
      1. [Delete Solicitation](Delete-Solicitation)
      2. [Delete Shareable](Delete-Shareable)
      3. [Delete User](Delete-User)

5)  User Models

    1. [Base User Model](MODELS-Base-User-Model)
    2. [Unauthorized User Model](MODELS-Unauthorized-User-Model)
    3. [Authorized User Model](MODELS-Authorized-User-Model)
    4. [Group User Model](MODELS-Group-User-Model)
    5. [Admin User Model](MODELS-Admin-User-Model)

6)  Entity Models -- Models must be NOUNS "request" and "offer" are verbs as well as nouns
    1. [Type Model](MODELS-Type-Model)
    2. [Shareable Model](MODELS-Shareable-Model)
    3. [Beneficiary Model](MODELS-Beneficiary-Model)
       - This is actually not the right word. We want a noun to describe the act of benefitting from a shared resource. My mind is drawing a blank ...
       - I think I also don't completely understand the relationship
    4. [Message Model](MODELS-Message-Model)
    5. [Assistance Model](MODELS-Assistance-Model) -- was "Offer"
    6. [Solicitation Model](MODELS-Solicitation-Model) -- was "Request"
    7. [Timeline Model](MODELS-Timeline-Model)

=========

# FROM OLD TECH SPEC. IGNORE

    2.1.1.
        2.2. Collaboration Diagrams
            2.2.1. SHAREABLE: READ
                2.2.1.1. ViewShareable
                2.2.1.2. SearchShareables
            2.2.2. ACCOUNT CONTROL: EXTERNAL
                2.2.2.1. Login
                2.2.2.2. Register
                2.2.2.3. RecoverPassword
            2.2.3. ACCOUNT CONTROL: INTERNAL
    2.2.3.1 EditProfile
    2.2.3.2. EditSchedule
    2.2.3.3. RenewMembership
    2.2.3.4. ChangePassword
    2.2.3.5. Logout
    2.2.3.6. DeleteAccount
            2.2.4. SHAREABLE: CREATE, UPDATE, DELETE
    2.2.4.1 AddShareable
    2.2.4.2. EditShareable
    2.2.4.3. DeleteShareable
            2.2.5. SHAREABLE: ANNOTATE
                2.2.5.1. RateShareable
                2.2.5.2. CommentOnShareable
                2.2.5.3. DeleteComment
            2.2.6. COMMUNICATIONS
                2.2.6.1. SendMessage
                2.2.6.2. ReadMessage
                2.2.6.3. DeleteMessage
                2.2.6.4. BlockUser
    1. Class Definitions and Diagrams
        3.1. User and Subclasses
            3.1.1. User and Subclasses Diagram
            3.1.2. User Definition
            3.1.3. Guttersnipe Definition
            3.1.4. Caretaker Definition
        3.2. Shareable and Parts
            3.2.1. Shareable and Parts
            3.2.2. Shareable Definition
            3.2.3. Time Definition,
            3.2.4. Thing Defintition
        3.3. 3.3.ER Class Diagram
    2. Screenshots from 0.2 release and Future Wireframes
        4.1. Front Page
        4.2. Create Shareable Wizard
            4.2.1. CreateShareable: Start
            4.2.2. CreateShareable: Instructions
            4.2.3. CreateShareable: Describe
            4.2.4. CreateShareable: Classify (I)
            4.2.5. CreateShareable: Classify(2)
            4.2.6. CreateShareable: Map
            4.2.7. CreateShareable: Schedule (1)
            4.2.8. CreateShareable: Schedule (2)
            4.2.9. CreateShareable: Schedule (3)
        4.3. SearchShareable
            4.3.1. SearchShareable:	ResultList
            4.3.2. SearchShareable:	ResultCalendar
            4.3.3. SearchShareable:	ResultMap
            4.3.4. SearchShareable:	SearchByCategory
            4.3.5. SearchShareable:	SearchByTag
            4.3.6. SearchSharable: SearchByLocation
            4.3.7. SearchShareable: SearchByTime
        4.4. Authentication
            4.4.1. SignIn
            4.4.2. SignUp
        4.5. Documentation
            4.5.1. Mission Page
            4.5.2. FAQ
            4.5.3. Presentation (2013)
                4.5.3.1. Start
                4.5.3.2. Objective
                4.5.3.3. Audience
