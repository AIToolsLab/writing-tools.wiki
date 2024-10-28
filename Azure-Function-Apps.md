2024-10-28

- Created an Azure Function app in devops@textfocals.com tenant.
- Needed to do it in `Canada Central` region; US East gave errors like [this](https://learn.microsoft.com/en-us/answers/questions/878011/cant-create-function-app-get-this-region-has-quota)
- Deployed a test function 

- [Created an Azure SQL database](https://portal.azure.com/#create/Microsoft.SQLDatabase)


We might want to use the Azure OpenAI endpoints instead, but caution:

> To detect and mitigate harmful use of the Azure OpenAI Service, Microsoft logs the content you send to the Completions and image generations APIs as well as the content it sends back. If content is flagged by the service's filters, it may be reviewed by a Microsoft full-time employee.

Make sure this is ok with our users and IRB....