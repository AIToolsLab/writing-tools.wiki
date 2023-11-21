[Azure Key Vault](https://azure.microsoft.com/en-us/products/key-vault/) is the one place where we will be able to store and share all of our API, DBMS, and OAuth secrets. 

Here is how you can access it:

1. Create a free [Azure for Students](https://azure.microsoft.com/en-us/free/students/) account.
2. Install [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) and sign-in.
3. Ask [@kcarnold](https://github.com/kcarnold) to be added as Key Vault Secrets User.
4. Use this vault URI to access the secrets: https[]()://arnoldlab.vault.azure.net/

Run this [program](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/keyvault/azure-keyvault-secrets/samples) as a test:

```
pip install azure-keyvault-secrets azure-identity
```

```python
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential

VAULT_URL = "https://arnoldlab.vault.azure.net/"

credential = DefaultAzureCredential()
client = SecretClient(vault_url=VAULT_URL, credential=credential)

bank_secret = client.get_secret("TEST")
print(f"Secret with name '{bank_secret.name}' was found with value '{bank_secret.value}'.")
```

You should get the following output: `Secret with name 'TEST' was found with value 'thisisatestkey'.`