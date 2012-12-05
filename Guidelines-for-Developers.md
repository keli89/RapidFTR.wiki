For developers submitting pull requests for review, please do keep in mind the following: 

1. For Web(RoR) submissions, one must write good unit tests (in rspec) and appropriate functional test (in cucumber/capybara). 

2. For Android submissions, Robolectric tests for unit test coverage must be written. RapidFTR uses Robotium (http://code.google.com/p/robotium/) for integration tests -- and hence appropriate coverage must also be present in robotium tests.

We would like to have unit test that cover all the scenarios (positive & negative) and functional tests for the happy path scenario.

Please do see some of the older commits done by other developers for better understanding, or send an email for clarifications to the RapidFTR mailing list.
