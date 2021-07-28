This text was originally written for the [VaccinateTheStates](https://github.com/CAVaccineInventory/) playbooks, and mostly exists for historical value as it documents the story behind this bot.


Velma Bot was a discord bot implemented towards the end of the VaccinateTheStates project for the purpose of automatically querying the VIAL API and posting the number of sites that needed matching into discord twice a day and also upon request. The bot also had functionality that regularly logged data on the number of sites that needed matching and allowed users in discord to request that the bot generate and send a graph of this data for the prior 24 hour period. The goal of velmabot was to make it easier for web bankers to check how many sites needed matching and provide periodic reminders to help people remember to log into velma to match sites.

The data logged by this bot is available at https://gist.github.com/MoralCode/87fc75a4712441dd56653c0c3298b674

Development, Deployment, and Running the bot
The bot was developed at https://github.com/MoralCode/velmabot/. Deployment and hosting was achieved by packaging the bot as a Docker image published to the GitHub Package registry. This was then downloaded and self-hosted by the bot’s creator on a spare PC at home running docker. 

This bot was custom-built for the VaccinateTheStates project and very likely has no further ongoing use without further adaptation since it depends on an authenticated API endpoint provided by VIAL in order to fetch the data that it was designed to fetch. That said, it may still have educational value since it is an example of a simple discord bot that interacted with a small piece of the VIAL infrastructure.

In order to get the bot working again, a discord server and an API key for an instance of VIAL will be needed. Minor changes will also likely need to be made to the code to ensure that the bot makes requests to the correct url so that it can connect to this instance of VIAL.
