# Hydra-screening-service
This service is responsible for managing a screening. A screening is an interview session for a potential associate. It is the most complex service and contains the largest area of functionality. The screening bean is as follows:

* Screening
  * Integer screeningId
  * SimpleTrainer trainer
  * SimpleTrainee trainee
  * SkillType skillType
  * Double compositeScore
  * String aboutMeCommentary
  * String generalCommentary
  * String softSkillCommentary
  * Date startDateTime
  * Date endDateTime
  * Boolean softSkillsVerdict

## Issues
* Swagger has been commented out to allow tests to pass since Swagger is interfering with loading ApplicationContext. Suggested solution is to mock the desired Swagger beans using Mockito or a similar mocking framework.

## For further iterations
* Adding endpoint tests. REST-assured framework is suggested for this. For example of usage, check testing suite in Hydra-Question-Service.
* Adding integration testing between services. This requires both services to be running and adequate RabbitMQ configuration.