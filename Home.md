Welcome to the so222et-examination wiki!

# Architecture

[[/images/design.png]]

## Klient
Klienten är en webbläsare. På klienten planerar jag använda React eller webcomponents.

## Server
Amazon Web Services. ”Serverless”. Lambda-funktioner.

## Notifikationer
Med Lambda-funktionerna i AWS kan man skicka meddelanden till Slack och Messenger.

Slack: https://aws.amazon.com/blogs/aws/new-slack-integration-blueprints-for-aws-lambda/

Messenger: https://aws.amazon.com/blogs/compute/create-and-deploy-a-chat-bot-to-aws-lambda-in-five-minutes/

## Github
Webhooks från Github kommunicerar med API. API pratar med Lambda-funktioner som i sin tur uppdaterar databas/notifikationer/client.

## Databas
För att kunna informera en användare om vad som hände sedan sist man loggade in vill jag spara information om när en användare senast var aktiv och sedan avisera alla nya händelser när användaren loggar in igen.
Genom Amazon Web Services kan man använda DynamoDB.
