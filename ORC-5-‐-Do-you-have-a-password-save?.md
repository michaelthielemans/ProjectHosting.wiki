#Kubernetes Vault

Om onze 'secrets', certificaten en wachtwoorden veilig op te slaan zullen we gebruik maken van Hashicorp vault.

# Externe wachtwoord database

Wachtwoorden voor de infrastructuur dienen ook opgeslagen te worden buiten de cluster omgeving. Indien het cluster zou 'crashen' moet de administrator nog steeds toegang te hebben tot de wachtwoorden. Elke administrator zal zijn wachtwoorden opslaan in een persoonlijke wachtwoord database. Een voorbeeld hiervan is Keepass.